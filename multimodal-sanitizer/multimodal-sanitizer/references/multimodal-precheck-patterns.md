# Multimodal Precheck Patterns — Reference Guide

> Catalogue of common audio-visual dataset failure modes, expected tensor shape conventions, and sanitization recipes. `multimodal-sanitizer` should consult this file when selecting checks and writing diagnostic logic, so checks stay consistent with well-known failure patterns instead of being reinvented ad hoc per request.

---

## 1. Audio Failure Modes

### 1.1 Sample Rate Mismatch
**Symptom:** MFCC/spectrogram feature matrices have inconsistent time-axis length across the dataset even though duration is constant; `DataLoader` collation fails with a shape mismatch error deep in a batch stack call.
**Root cause:** Source audio files recorded/exported at different sample rates (commonly 44100Hz or 48000Hz) get loaded without explicit resampling, so `librosa.load(path, sr=None)` returns arrays of different effective time resolution per file.
**Detection:** Compare `librosa.get_samplerate(path)` (fast, doesn't load full waveform) across all files before committing to a full load pass.
**Sanitization recipe:**
```python
y, sr = librosa.load(path, sr=TARGET_SAMPLE_RATE)  # librosa resamples automatically when sr is explicit
```
Never use `sr=None` in a production loading pipeline unless sample rate is already guaranteed uniform — `sr=None` preserves the file's native rate, which is exactly the bug.

### 1.2 Channel Count Mismatch (Mono vs Stereo)
**Symptom:** Some feature matrices come out 1D, others 2D with an extra leading dimension; concatenation/stacking fails with dimension mismatch.
**Root cause:** Dataset is a mix of mono and stereo recordings; `librosa.load(path, mono=False)` returns shape `(2, n_samples)` for stereo and `(n_samples,)` for mono, and downstream code assumes one or the other.
**Detection:** Load with `mono=False` and check `y.ndim` — 1 means mono, 2 means multi-channel with `y.shape[0]` channels.
**Sanitization recipe:**
```python
y, sr = librosa.load(path, sr=TARGET_SR, mono=True)  # forces downmix to mono at load time
```

### 1.3 Duration / Padding-Truncation Inconsistency
**Symptom:** Feature matrices have varying time-axis length even after fixing sample rate; batching fails or requires per-batch dynamic padding that wasn't intended.
**Root cause:** Source clips have different raw durations and no fixed-length truncation/padding step was applied before feature extraction.
**Detection:** Check `len(y) / sr` (duration in seconds) across all files; flag anything outside expected duration ± tolerance.
**Sanitization recipe:**
```python
target_len = int(TARGET_DURATION_SEC * sr)
if len(y) > target_len:
    y = y[:target_len]                      # truncate
else:
    y = np.pad(y, (0, target_len - len(y)))  # zero-pad
```
Apply this AFTER resampling/mono-downmix, so the target length is computed against the final sample rate.

### 1.4 MFCC/Spectrogram Shape Drift
**Symptom:** `n_mfcc` dimension is consistent but the time-frame dimension varies by 1-2 frames across otherwise-identical-duration clips.
**Root cause:** `librosa.feature.mfcc`'s frame count depends on `hop_length`/`n_fft` and exact sample count, which can differ by rounding even at "the same" duration if duration wasn't exactly fixed before feature extraction (see 1.3).
**Detection:** Compare `mfcc.shape` across the full dataset after Step 1.3's fix is applied; any residual variance points to duration truncation not being applied before feature extraction, not after.
**Sanitization recipe:** Fix duration (1.3) before computing MFCCs, not after. If frame-level padding is still needed, pad/truncate the resulting feature matrix explicitly on the time axis, not the waveform.

### 1.5 Silent or Corrupt Audio Files
**Symptom:** Model loss stagnates on a subset of samples repeatedly, or NaN loss appears intermittently.
**Root cause:** Some source files are silent (all zeros), extremely short, or corrupted during collection/labeling.
**Detection:** Check `np.abs(y).max()` — near-zero max amplitude across the whole clip indicates silence. Check `np.isnan(y).any()` / `np.isinf(y).any()` for corrupt decode results.
**Sanitization recipe:** Flag and exclude from the dataset (do not silently fill with noise) — silence often indicates a labeling/collection error worth investigating, not a preprocessing bug to paper over.

## 2. Vision Failure Modes

### 2.1 Resolution Inconsistency
**Symptom:** `RuntimeError: stack expects each tensor to be equal size` when batching.
**Root cause:** Source frames extracted at inconsistent resolution (common when frames come from videos captured at different settings, or from a mix of pre-existing images and newly extracted video frames) and no explicit `resize()` step exists before tensor conversion.
**Detection:** Check `img.size` (PIL returns `(width, height)`) across all files.
**Sanitization recipe:**
```python
img = img.resize(TARGET_SIZE, Image.BILINEAR)  # or Image.LANCZOS for higher quality downsampling
```

### 2.2 Channel Mismatch (RGB vs Grayscale vs RGBA)
**Symptom:** Tensor shape has 1, 3, or 4 channels inconsistently; model's first conv layer throws a channel mismatch error, or silently broadcasts incorrectly.
**Root cause:** Mixed source formats — some images are grayscale (`L` mode), some have an alpha channel (`RGBA`, common with PNGs), some are standard RGB (`RGB` mode) — and no explicit `.convert()` normalizes mode before tensor conversion.
**Detection:** Check `img.mode` / `len(img.getbands())` across all files.
**Sanitization recipe:**
```python
img = img.convert("RGB")  # standardizes to 3-channel RGB regardless of source mode
```
Note: converting grayscale to RGB via `.convert("RGB")` duplicates the single channel across 3 channels — this is standard practice but means grayscale-source images carry no extra color information even after conversion; worth knowing if that matters for the model's assumptions.

### 2.3 Normalization Range Mismatch
**Symptom:** Loss curve looks fine early then diverges/NaNs after a few epochs; or model trains but validation performance is inexplicably poor.
**Root cause:** Some part of the pipeline normalizes to `[0, 1]` (dividing by 255), another part expects `[-1, 1]` (subtracting 0.5, dividing by 0.5) or mean/std ImageNet-style normalization, and the two disagree somewhere in the pipeline — commonly when combining a custom loader with a pretrained model's expected preprocessing.
**Detection:** Print `arr.min()`, `arr.max()`, `arr.mean()` at each stage of the pipeline (raw load, after `ToTensor()`, after any custom normalize step) and confirm it matches what the model architecture (especially pretrained backbones) expects.
**Sanitization recipe:** Pick one normalization convention and apply it exactly once, as late as possible in the pipeline (ideally inside the `Dataset.__getitem__`, not pre-baked into stored files). If using a pretrained backbone (e.g., ResNet, CLIP), match its documented expected normalization exactly rather than a generic `[0,1]` or `[-1,1]` choice.

### 2.4 Batch Tensor Dimension Order (NCHW vs NHWC)
**Symptom:** Model runs but produces nonsensical outputs, or throws a shape error only at a specific layer deep in the network.
**Root cause:** PyTorch expects `NCHW` (batch, channels, height, width); PIL/`numpy` arrays from `np.array(img)` are `HWC`; some code paths convert with `permute`/`transpose`, others forget to, producing silently-wrong-but-shape-valid tensors when channel count equals a spatial dimension (a notorious "3-channel 3x3 crop" style silent bug, though rare in practice, worth explicitly checking for at unusual small resolutions).
**Detection:** Explicitly print `.shape` immediately before feeding a batch into the model and confirm dimension order matches `(N, C, H, W)`.
**Sanitization recipe:**
```python
tensor = torch.from_numpy(arr).permute(2, 0, 1)  # HWC -> CHW for a single image
# then torch.stack(...) across the batch dimension, or use torchvision.transforms.ToTensor()
# which handles the HWC->CHW permutation and [0,255]->[0,1] scaling in one step
```

### 2.5 Corrupt / Unreadable Images
**Symptom:** `DataLoader` worker crashes with a `PIL.UnidentifiedImageError` mid-epoch, often intermittently depending on `num_workers` and shuffle order.
**Root cause:** Truncated downloads, zero-byte files, or files with a mismatched extension (e.g., a `.jpg` that's actually not a valid JPEG).
**Detection:** Attempt `Image.open(path).verify()` (lightweight validity check that doesn't fully decode) as a pre-training pass over the full dataset.
**Sanitization recipe:** Exclude corrupt files from the manifest used by the `Dataset` class; log excluded files so label counts can be cross-checked afterward (excluding files silently changes class balance — always report what was excluded and why).

## 3. Cross-Modal Alignment Failure Modes

### 3.1 Audio-Visual Timestamp Misalignment
**Symptom:** Model trains without crashing but multimodal fusion doesn't improve over single-modality baselines, or the model appears to learn a degenerate shortcut.
**Root cause:** Audio and video frames extracted from the same source clip using different timestamp conventions (e.g., video frames sampled at fixed FPS starting from `t=0`, audio features windowed with a different hop convention), so "frame 12" and "audio window 12" don't actually correspond to the same real-world moment.
**Detection:** For a sample of clips, explicitly compute and compare the wall-clock timestamp each modality's segment corresponds to, not just the index — index alignment is not the same as time alignment.
**Sanitization recipe:** Derive both modalities' segment boundaries from the same source timestamp reference (e.g., both computed from `frame_number / fps` and `sample_number / sample_rate` against a shared clip start time), rather than assuming index `i` means the same thing in both streams.

### 3.2 File-to-Label Mapping Gaps (Orphans / Missing)
**Symptom:** `KeyError` or silent `None` label during training; or `DataLoader` returns fewer samples than expected file count with no explanation.
**Root cause:** Label file (CSV/JSON) and the audio/image file directories drift out of sync over the course of a project — files added without labels, labels added for files later deleted/renamed, filename convention changes mid-project.
**Detection:** Compute set difference between `{ids in audio dir}`, `{ids in image dir}`, and `{ids in label file}` — any non-empty difference is a bug to resolve before training, not to silently drop.
**Sanitization recipe:** Never silently drop mismatched entries inside the `Dataset.__getitem__` (this causes epoch-to-epoch inconsistent dataset size, which breaks some training assumptions). Resolve mismatches explicitly by fixing the source data or explicitly building and saving a clean, fixed manifest file that all three checks agree on.

### 3.3 Label Set Inconsistency
**Symptom:** `CrossEntropyLoss` throws an index-out-of-range error partway through an epoch, or produces implausibly high loss on specific batches.
**Root cause:** Label file contains string category names that get mapped to integer indices inconsistently across a train/val split, or a rare/typo'd label value slips through that wasn't in the label-to-index mapping built from the training set alone.
**Detection:** Build the label vocabulary from the FULL dataset (all splits) before creating any split-specific `label2idx` mapping, and assert every label value found in the raw label file is present in that vocabulary.
**Sanitization recipe:** Build and save one canonical `label2idx.json` from the complete dataset up front; every split and every `Dataset` instance loads from this single file rather than each rebuilding its own mapping.

## 4. Expected Tensor Shape Standards (Reference Defaults)

These are common conventions, not universal laws — always confirm against the actual model architecture being used. Listed here as sensible defaults to start from.

| Modality | Convention | Shape |
|---|---|---|
| Raw audio waveform (mono) | 1D array | `(n_samples,)` |
| Raw audio waveform (stereo) | 2D array | `(2, n_samples)` |
| MFCC features | 2D array | `(n_mfcc, n_frames)` — e.g., `(40, T)` |
| Mel spectrogram | 2D array | `(n_mels, n_frames)` — e.g., `(128, T)` |
| Batched audio features (for CNN input) | 4D tensor | `(N, 1, n_mfcc, n_frames)` — channel dim added for 2D conv |
| Single image (PIL, raw) | `(W, H)` via `.size`; array is `(H, W, C)` | e.g., `(224, 224, 3)` array shape |
| Single image tensor (PyTorch, post-transform) | `(C, H, W)` | e.g., `(3, 224, 224)` |
| Batched images (PyTorch) | `(N, C, H, W)` | e.g., `(32, 3, 224, 224)` |
| Fused multimodal batch (concatenated features) | `(N, D_audio + D_visual + ...)` | Confirm feature dims are pooled/flattened to matching batch dimension before concatenation |

## 5. General Sanitization Principles

- **Fix order matters:** resample/downmix audio and fix resolution/channels for images BEFORE computing derived features (MFCC, spectrograms) — fixing after produces inconsistent derived shapes even if raw fixes are correct.
- **Never silently drop or mutate data without logging what and why** — a sanitizer that silently excludes 5% of a dataset changes class balance and experiment reproducibility; every exclusion must be logged with file path and reason.
- **Write sanitized outputs to a new directory, never overwrite raw source data in place** — raw data should remain the immutable ground truth for re-running sanitization with different parameters later.
- **Build canonical mappings (label2idx, file manifests) once, from the full dataset, and share them across all splits/`Dataset` instances** — rebuilding per-split invites the exact drift described in 3.3.
- **Validate after every pipeline stage, not just at the start** — a bug introduced by the feature-extraction step itself (e.g., 1.4) won't show up in a check that only inspects raw files.
