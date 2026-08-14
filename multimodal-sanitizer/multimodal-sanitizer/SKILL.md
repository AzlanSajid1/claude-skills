---
name: multimodal-sanitizer
description: Inspects audio-visual (and other multimodal) dataset pipelines for the preprocessing bugs that silently crash training or corrupt loss curves — sample rate/channel mismatches in librosa, image resolution/channel/normalization mismatches in PIL, tensor shape mismatches, and audio-visual-label misalignment. Generates a standalone diagnostic validation script the user runs BEFORE training, not a training script itself. Use this skill whenever Azlan mentions training crashes, NaN/distorted loss curves, "check my dataset," "validate my preprocessing," shape mismatch errors, librosa/PIL/torchaudio errors, or is working on the Multimodal Emotion Recognition System's data pipeline. Always inspect the actual code/data the user provides before generating checks — do not assume dataset structure that hasn't been shown.
---

# Multimodal Sanitizer

Generates pre-training diagnostic scripts that catch multimodal dataset bugs before they burn a training run. This skill's output is always a **validation script that runs and reports**, never a silent auto-fixer that changes data without telling the user what it found and why.

## Core Principle: Diagnose Before Training, Never Guess the Fix

Training crashes and distorted loss curves from data bugs are expensive to debug from inside a training loop (stack traces point at the model, not the data). The fix is to front-load validation as a separate, fast, standalone pass over the dataset that fails loudly and specifically — "audio file `clip_0231.wav` has sample rate 44100, expected 16000" — instead of a generic `RuntimeError: shape mismatch` three hours into training.

Two rules:
1. **Never assume the user's dataset schema.** Ask for or read the actual data loading code, folder structure, or a sample batch before generating checks. A generic "one-size-fits-all" validator that doesn't match their actual file layout produces false confidence.
2. **Report, don't silently mutate.** The generated script's job is to find and clearly report problems (with exact file paths, exact shapes, exact expected-vs-actual values). Where an automatic fix is safe and standard (e.g., resampling audio, resizing images), offer it as an explicit, separately-run "sanitize" mode — never bundle silent mutation into the "check" mode.

## Trigger Conditions

Activate when Azlan:
- Reports training crashes, NaN losses, exploding/flat/distorted loss curves
- Mentions shape mismatch errors, librosa/PIL/torchaudio/torchvision errors
- Asks to "validate," "sanity check," "audit," or "sanitize" his dataset or preprocessing pipeline
- Is working on the Multimodal Emotion Recognition System's data loading/preprocessing code
- Shares a `Dataset`/`DataLoader` class or preprocessing script and asks for review

Do NOT activate for general model architecture debugging unrelated to data loading, or for training loop / optimizer bugs — that's a different failure class (though flag if root cause turns out to be data-related after inspection).

## Step-by-Step Diagnostic Workflow

### Step 1: Inspect Before Generating
Before writing any validation code, gather:
- The actual dataset folder structure (ask for `tree` output or a directory listing if not provided)
- The current preprocessing/`Dataset` class code, if it exists
- What audio/image libraries and target formats are in use (librosa vs torchaudio, PIL vs cv2, target sample rate, target resolution)
- The expected label format and how audio/video/labels are supposed to correspond (filename convention, index alignment, separate metadata CSV, etc.)

If any of this is missing and can't be reasonably inferred from what's shared, ask — do not generate a validator against invented assumptions about file naming or folder layout.

### Step 2: Load Reference Patterns
Read `references/multimodal-precheck-patterns.md` for the full catalogue of failure modes, expected tensor shape conventions, and sanitization recipes before building the script — this keeps checks consistent with known common bug patterns rather than reinventing checks ad hoc each time.

### Step 3: Select Applicable Checks
Not every project needs every check. Select from three categories based on what modalities/pipeline the user actually has:

**Audio checks** (if audio pipeline present):
- Sample rate consistency across all files
- Channel count (mono vs stereo) consistency
- Duration / truncation-padding consistency
- Feature matrix shape consistency (MFCC/spectrogram output dimensions)
- Silence/empty-file detection
- NaN/Inf detection in loaded waveforms or features

**Vision checks** (if vision pipeline present):
- Resolution consistency (or documented expected variation before resize)
- Channel mismatch (RGB vs grayscale vs RGBA)
- Normalization range (0-1 vs 0-255 vs mean/std-normalized) consistency
- Batch tensor dimension order (NCHW vs NHWC) consistency
- Corrupt/unreadable image detection

**Cross-modal alignment checks** (if multiple modalities + labels):
- Audio-visual timestamp/frame alignment
- File-to-label mapping completeness (every audio/video file has a label, no orphans)
- Label set consistency (no unexpected label values, no missing label files)
- Sample count parity across modalities (same number of audio clips, video clips, and labels)

### Step 4: Generate the Diagnostic Script
Use the template below as the base structure. Adapt paths, expected shapes, and checks to what was gathered in Step 1 — do not paste the template unmodified with placeholder values still in it.

The script must:
- Run as a standalone pass over the dataset, independent of the training loop
- Print a clear PASS/FAIL summary per check, with counts (e.g., "src rate mismatch: 12/500 files")
- Print specific offending file paths (capped at a reasonable number, e.g., first 10, with a total count) — not just aggregate stats
- Exit with a non-zero-equivalent clear FAIL banner if any check fails, so it's obvious at a glance whether it's safe to start training
- Separate "check" (report-only) from "sanitize" (auto-fix) logic into clearly distinct functions/modes, per the Core Principle above

### Step 5: Summarize Findings in Plain Language
After presenting the script, if the user runs it and shares output, interpret the results in plain terms tied back to what's actually broken (e.g., "23 of your audio files are 44.1kHz instead of 16kHz — this is almost certainly why your MFCC feature matrices have inconsistent shapes and your DataLoader is crashing on batch collation") rather than just restating the printed output.

## Executable Python Template

This is the base structure to adapt — not a fill-in-the-blanks placeholder to hand back verbatim. Adjust imports, paths, expected constants, and which check functions are included based on Step 1/3.

```python
"""
multimodal_sanitizer.py
Standalone pre-training diagnostic script for audio-visual dataset pipelines.
Run this BEFORE training. It does not touch the training loop or model code.

Usage:
    python multimodal_sanitizer.py --mode check      # report-only, default
    python multimodal_sanitizer.py --mode sanitize    # applies safe auto-fixes, writes to a new output dir
"""

import argparse
import os
import sys
from collections import defaultdict, Counter

import numpy as np
import librosa
from PIL import Image
import torch

# ---------------------------------------------------------------------------
# CONFIG — adapt these to the actual project before running
# ---------------------------------------------------------------------------
AUDIO_DIR = "data/audio"
IMAGE_DIR = "data/frames"
LABEL_PATH = "data/labels.csv"

EXPECTED_SAMPLE_RATE = 16000
EXPECTED_CHANNELS = 1          # mono
EXPECTED_DURATION_SEC = 3.0
EXPECTED_N_MFCC = 40

EXPECTED_IMG_SIZE = (224, 224)
EXPECTED_IMG_CHANNELS = 3      # RGB
EXPECTED_NORM_RANGE = (0.0, 1.0)

MAX_REPORTED_FILES = 10


# ---------------------------------------------------------------------------
# RESULT COLLECTOR
# ---------------------------------------------------------------------------
class CheckResult:
    def __init__(self, name):
        self.name = name
        self.total = 0
        self.failures = []  # list of (file_path, reason)

    def add(self, file_path, ok, reason=None):
        self.total += 1
        if not ok:
            self.failures.append((file_path, reason))

    def report(self):
        n_fail = len(self.failures)
        status = "PASS" if n_fail == 0 else "FAIL"
        print(f"\n[{status}] {self.name}: {n_fail}/{self.total} files failed")
        if n_fail:
            for fp, reason in self.failures[:MAX_REPORTED_FILES]:
                print(f"    - {fp}: {reason}")
            if n_fail > MAX_REPORTED_FILES:
                print(f"    ... and {n_fail - MAX_REPORTED_FILES} more")
        return n_fail == 0


# ---------------------------------------------------------------------------
# AUDIO CHECKS
# ---------------------------------------------------------------------------
def check_audio_sample_rate(audio_dir):
    result = CheckResult("Audio sample rate consistency")
    for fname in sorted(os.listdir(audio_dir)):
        if not fname.lower().endswith((".wav", ".flac", ".mp3")):
            continue
        fpath = os.path.join(audio_dir, fname)
        try:
            sr = librosa.get_samplerate(fpath)
            ok = sr == EXPECTED_SAMPLE_RATE
            reason = None if ok else f"got {sr}Hz, expected {EXPECTED_SAMPLE_RATE}Hz"
            result.add(fpath, ok, reason)
        except Exception as e:
            result.add(fpath, False, f"failed to read: {e}")
    return result


def check_audio_channels_and_nan(audio_dir):
    result = CheckResult("Audio channel count + NaN/Inf check")
    for fname in sorted(os.listdir(audio_dir)):
        if not fname.lower().endswith((".wav", ".flac", ".mp3")):
            continue
        fpath = os.path.join(audio_dir, fname)
        try:
            y, sr = librosa.load(fpath, sr=None, mono=False)
            n_channels = 1 if y.ndim == 1 else y.shape[0]
            has_nan = np.isnan(y).any() or np.isinf(y).any()
            ok = (n_channels == EXPECTED_CHANNELS) and not has_nan
            reason = None
            if n_channels != EXPECTED_CHANNELS:
                reason = f"got {n_channels} channel(s), expected {EXPECTED_CHANNELS}"
            elif has_nan:
                reason = "contains NaN/Inf values"
            result.add(fpath, ok, reason)
        except Exception as e:
            result.add(fpath, False, f"failed to read: {e}")
    return result


def check_mfcc_shape(audio_dir):
    result = CheckResult("MFCC feature matrix shape consistency")
    expected_frames = None
    for fname in sorted(os.listdir(audio_dir)):
        if not fname.lower().endswith((".wav", ".flac", ".mp3")):
            continue
        fpath = os.path.join(audio_dir, fname)
        try:
            y, sr = librosa.load(fpath, sr=EXPECTED_SAMPLE_RATE, mono=True)
            mfcc = librosa.feature.mfcc(y=y, sr=sr, n_mfcc=EXPECTED_N_MFCC)
            if expected_frames is None:
                expected_frames = mfcc.shape[1]
            ok = mfcc.shape[0] == EXPECTED_N_MFCC and mfcc.shape[1] == expected_frames
            reason = None if ok else f"got shape {mfcc.shape}, expected ({EXPECTED_N_MFCC}, {expected_frames})"
            result.add(fpath, ok, reason)
        except Exception as e:
            result.add(fpath, False, f"failed to compute MFCC: {e}")
    return result


# ---------------------------------------------------------------------------
# VISION CHECKS
# ---------------------------------------------------------------------------
def check_image_resolution_and_channels(image_dir):
    result = CheckResult("Image resolution + channel consistency")
    for fname in sorted(os.listdir(image_dir)):
        if not fname.lower().endswith((".jpg", ".jpeg", ".png", ".bmp")):
            continue
        fpath = os.path.join(image_dir, fname)
        try:
            with Image.open(fpath) as img:
                size_ok = img.size == EXPECTED_IMG_SIZE
                n_channels = len(img.getbands())
                channels_ok = n_channels == EXPECTED_IMG_CHANNELS
                ok = size_ok and channels_ok
                reasons = []
                if not size_ok:
                    reasons.append(f"size {img.size} != expected {EXPECTED_IMG_SIZE}")
                if not channels_ok:
                    reasons.append(f"{n_channels} channels ({img.mode}) != expected {EXPECTED_IMG_CHANNELS}")
                result.add(fpath, ok, "; ".join(reasons) if reasons else None)
        except Exception as e:
            result.add(fpath, False, f"failed to open (possibly corrupt): {e}")
    return result


def check_image_normalization_range(image_dir, sample_n=50):
    """Spot-checks a sample of images for the raw pixel range before normalization.
    Adjust this check if normalization already happens in the Dataset __getitem__."""
    result = CheckResult("Image raw pixel range sanity check")
    files = [f for f in sorted(os.listdir(image_dir))
             if f.lower().endswith((".jpg", ".jpeg", ".png", ".bmp"))][:sample_n]
    for fname in files:
        fpath = os.path.join(image_dir, fname)
        try:
            with Image.open(fpath) as img:
                arr = np.array(img)
                lo, hi = arr.min(), arr.max()
                # raw PIL load should be 0-255 before any normalization step
                ok = lo >= 0 and hi <= 255 and hi > 1  # catches accidental pre-normalization on disk
                reason = None if ok else f"pixel range [{lo}, {hi}] looks pre-normalized or corrupt"
                result.add(fpath, ok, reason)
        except Exception as e:
            result.add(fpath, False, f"failed to open: {e}")
    return result


# ---------------------------------------------------------------------------
# CROSS-MODAL ALIGNMENT CHECKS
# ---------------------------------------------------------------------------
def check_label_alignment(audio_dir, image_dir, label_path):
    result = CheckResult("Cross-modal file-to-label alignment")
    if not os.path.exists(label_path):
        result.add(label_path, False, "label file not found")
        return result

    import csv
    labeled_ids = set()
    with open(label_path, newline="") as f:
        reader = csv.DictReader(f)
        for row in reader:
            # adapt key name to actual CSV schema
            labeled_ids.add(row.get("id") or row.get("filename"))

    audio_ids = {os.path.splitext(f)[0] for f in os.listdir(audio_dir)
                 if f.lower().endswith((".wav", ".flac", ".mp3"))}
    image_ids = {os.path.splitext(f)[0] for f in os.listdir(image_dir)
                 if f.lower().endswith((".jpg", ".jpeg", ".png", ".bmp"))}

    missing_labels = (audio_ids | image_ids) - labeled_ids
    orphan_labels = labeled_ids - (audio_ids | image_ids)
    audio_only = audio_ids - image_ids
    image_only = image_ids - audio_ids

    for _id in sorted(missing_labels):
        result.add(_id, False, "no matching label entry")
    for _id in sorted(orphan_labels):
        result.add(_id, False, "label exists but no matching audio/image file")
    for _id in sorted(audio_only):
        result.add(_id, False, "audio file has no matching image/frame")
    for _id in sorted(image_only):
        result.add(_id, False, "image/frame has no matching audio file")

    if not (missing_labels or orphan_labels or audio_only or image_only):
        result.add("(all files)", True)

    return result


# ---------------------------------------------------------------------------
# MAIN
# ---------------------------------------------------------------------------
def run_checks():
    print("=" * 70)
    print("MULTIMODAL SANITIZER — pre-training diagnostic pass")
    print("=" * 70)

    results = []
    if os.path.isdir(AUDIO_DIR):
        results.append(check_audio_sample_rate(AUDIO_DIR))
        results.append(check_audio_channels_and_nan(AUDIO_DIR))
        results.append(check_mfcc_shape(AUDIO_DIR))
    if os.path.isdir(IMAGE_DIR):
        results.append(check_image_resolution_and_channels(IMAGE_DIR))
        results.append(check_image_normalization_range(IMAGE_DIR))
    if os.path.isdir(AUDIO_DIR) and os.path.isdir(IMAGE_DIR):
        results.append(check_label_alignment(AUDIO_DIR, IMAGE_DIR, LABEL_PATH))

    all_pass = all(r.report() for r in results)

    print("\n" + "=" * 70)
    if all_pass:
        print("RESULT: ALL CHECKS PASSED — safe to proceed to training")
    else:
        print("RESULT: FAILURES FOUND — resolve before training, see details above")
    print("=" * 70)
    return all_pass


def run_sanitize():
    """Auto-fix mode: only safe, standard, well-understood transforms.
    Writes to a NEW output directory — never overwrites raw source data."""
    print("Sanitize mode: implement targeted fixes here based on what `check` mode found.")
    print("Examples: librosa.resample() for sample rate, Image.convert('RGB') for channels,")
    print("Image.resize() for resolution. Always write outputs to a separate directory,")
    print("never overwrite the original dataset in place.")
    raise NotImplementedError("Fill in specific fixes once check-mode results identify what's actually broken.")


if __name__ == "__main__":
    parser = argparse.ArgumentParser()
    parser.add_argument("--mode", choices=["check", "sanitize"], default="check")
    args = parser.parse_args()

    if args.mode == "check":
        ok = run_checks()
        sys.exit(0 if ok else 1)
    else:
        run_sanitize()
```

## Validation Checklist (confirm before handing script to user)

- [ ] Script paths/constants match the user's actual folder structure, not generic placeholders left unfilled
- [ ] Only checks relevant to the user's actual modalities are included (don't include vision checks for an audio-only pipeline)
- [ ] Every check reports specific failing file paths, not just pass/fail counts
- [ ] Check mode and sanitize mode are clearly separated; sanitize mode never overwrites raw source data in place
- [ ] Expected constants (sample rate, resolution, channel count, MFCC dims) were confirmed from the user's actual pipeline/config, not guessed
- [ ] Cross-modal alignment check uses the user's actual label file format and ID/filename convention
- [ ] Script is runnable standalone (`python multimodal_sanitizer.py`) without requiring the training loop to be imported
