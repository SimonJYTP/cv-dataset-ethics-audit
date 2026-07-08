# AGENTS.md

## Project identity

This repository is a research engineering project for AI-assisted ethical auditing of open-source computer vision datasets.

The project is not a model-training project. Do not build classifiers, detectors, recognition systems, or surveillance tools unless explicitly requested. The purpose is to inspect dataset annotations, labels, keypoints, metadata, documentation, and sampling patterns in order to identify ethically relevant risks.

## Global cautions

1. This project is not a model-training project. Do not add training code.
2. This project does not perform identity recognition, face recognition, person re-identification, or sensitive attribute inference.
3. All ethical judgments should be stated as audit leads or issues requiring human review. Do not automatically make final conclusions.

## Core research goal

Help the researcher audit open-source computer vision datasets, especially datasets containing people, bodies, faces, human keypoints, captions, bounding boxes, segmentation masks, or social-scene information.

The project focuses on:

1. Dataset documentation and provenance.
2. Label taxonomy and value assumptions.
3. Human-related labels and categories.
4. Human keypoints / body point annotations.
5. Missing, invisible, occluded, or ambiguous keypoints.
6. Representation and exclusion patterns.
7. Privacy and identifiability risks.
8. Context loss between image content and dataset labels.
9. Downstream misuse risks, especially surveillance, policing, profiling, labor control, and biometric inference.
10. Reproducible audit reports.

## Ethical constraints

When writing code or documentation, follow these constraints:

1. Do not infer sensitive attributes such as race, ethnicity, religion, sexuality, disability, health status, or political identity from images unless the dataset itself explicitly contains such labels and the task is to critically audit those labels.
2. Do not generate code for identifying private individuals.
3. Do not generate face recognition, person re-identification, or biometric matching pipelines.
4. Do not publish or copy raw images into reports by default.
5. If sample images are needed for local review, create references to local file paths or image IDs rather than duplicating images.
6. If images contain people, children, faces, private homes, hospitals, protests, detention, policing, or other sensitive contexts, flag them for manual review rather than making automatic ethical conclusions.
7. Treat AI-generated image descriptions as tentative signals, not ground truth.
8. Every audit output should distinguish between:
   - descriptive findings,
   - technical limitations,
   - ethical interpretations,
   - items requiring human review.

## Methodological principles

The project should produce reproducible, inspectable, and conservative findings.

Do:
- Prefer transparent statistics over opaque model judgments.
- Save intermediate tables as CSV or Parquet.
- Use deterministic sampling where possible.
- Add random seeds to sampling functions.
- Add tests for parsers and metric functions.
- Write clear docstrings and comments.
- Create small CLI scripts for repeatable workflows.
- Keep raw data out of Git.
- Keep personally identifiable image content out of generated reports.

Do not:
- Overclaim that a dataset is biased, discriminatory, or harmful without evidence.
- Treat dataset imbalance alone as sufficient proof of injustice.
- Treat AI descriptions as factual labels.
- Build tools that enable surveillance, identification, or profiling.

## Preferred workflow

For each dataset, follow this workflow:

1. Read the dataset documentation.
2. Create or update a config file in `configs/`.
3. Load annotation files from `data/annotations/`.
4. Generate a dataset profile:
   - number of images,
   - number of annotations,
   - categories,
   - human-related categories,
   - available annotation types.
5. Run label audit:
   - category frequencies,
   - human-object co-occurrence,
   - potentially sensitive or ambiguous labels,
   - label granularity.
6. Run keypoint audit if keypoints exist:
   - keypoint schema,
   - missingness by keypoint,
   - visibility / occlusion patterns,
   - person bounding-box size,
   - multi-person image frequency,
   - unusual or low-confidence annotation patterns.
7. Generate sample sheets for manual review.
8. Save results under `outputs/`.
9. Generate a markdown audit report.
10. Record assumptions, limitations, and unresolved ethical questions.

## Code style

Use Python 3.11 or later.

Prefer:
- pandas for tabular analysis,
- numpy for numerical analysis,
- pydantic or dataclasses for structured records,
- matplotlib for simple figures,
- pytest for tests,
- pathlib instead of raw string paths,
- type hints where useful.

Avoid unnecessary deep learning dependencies unless explicitly required.

## Reporting style

Reports should be written in clear academic Chinese unless the user requests English.

Each report should contain:

1. Dataset overview.
2. Annotation schema.
3. Descriptive statistics.
4. Label audit findings.
5. Keypoint or point annotation findings.
6. Privacy and identifiability concerns.
7. Context-loss concerns.
8. Downstream misuse concerns.
9. Limitations.
10. Items requiring manual review.

Do not write thesis chapters unless explicitly requested. This repository is currently for dataset auditing and evidence generation only.
