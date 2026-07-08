# CV Dataset Ethics Audit

This project provides a reproducible workflow for auditing open-source computer vision datasets from an applied ethics perspective.

The project currently focuses on dataset-level analysis rather than model training. It examines annotation files, label taxonomies, human-related categories, bounding boxes, keypoints, captions, metadata, and dataset documentation.

## Current phase

Phase 1: Build the audit pipeline.

The immediate goal is to create scripts and notebooks that can inspect datasets such as COCO Keypoints or Open Images and generate structured audit outputs.

## Research focus

The project investigates:

- informed consent and provenance issues,
- privacy and identifiability risks,
- label taxonomy and value assumptions,
- human keypoint / body point annotations,
- representation and exclusion patterns,
- context loss in visual annotations,
- potential downstream misuse,
- dataset documentation and governance gaps.

## What this project does not do

This project does not train computer vision models.

It does not build face recognition, person re-identification, biometric identification, surveillance, or profiling systems.

## Global cautions

1. This project is not a model-training project. Do not add training code.
2. This project does not perform identity recognition, face recognition, person re-identification, or sensitive attribute inference.
3. All ethical judgments should be stated as audit leads or issues requiring human review. Do not automatically make final conclusions.

## Directory structure

- `configs/`: dataset-specific configuration files.
- `data/`: local dataset files. Not tracked by Git.
- `docs/`: audit protocol and methodological notes.
- `notebooks/`: exploratory analysis.
- `src/`: reusable Python package.
- `scripts/`: command-line audit scripts.
- `outputs/`: generated audit tables, figures, notes, and reports.
- `tests/`: unit tests.

## Environment setup

Use Python 3.11 or later. The recommended dependency manager is `uv`.

Install the project with development dependencies:

```powershell
uv sync --extra dev --cache-dir .uv-cache
```

Run commands inside the managed environment:

```powershell
uv run --cache-dir .uv-cache pytest
uv run --cache-dir .uv-cache jupyter lab
```

## Basic workflow

1. Place annotation files under `data/annotations/`.
2. Create a dataset config file under `configs/`.
3. Run dataset profiling.
4. Run label audit.
5. Run keypoint audit if applicable.
6. Generate manual review samples.
7. Generate audit report.
