# MCV-US Dataset

MCV-US Dataset stands for **Median Cubital Vein Ultrasound Dataset**. It is a public ultrasound dataset for **object detection** of the **median cubital vein**.

This repository provides de-identified grayscale ultrasound images and YOLO-format bounding box annotations for vein detection research.

## Overview

- Dataset name: `MCV-US Dataset`
- Full name: `Median Cubital Vein Ultrasound Dataset`
- Modality: ultrasound
- Target: median cubital vein
- Task: object detection
- Annotation format: YOLO
- Classes: `vein`
- Total images: `1566`
- Subjects/sessions: `46`
- Split policy: subject-wise `8:1:1`
- Split result: `train/val/test = 1221/143/202`
- Extra metadata: not released beyond split folders

## Directory Structure

```text
.
|-- data.yaml
|-- LICENSE
|-- README.md
|-- train
|   |-- images
|   `-- labels
|-- val
|   |-- images
|   `-- labels
`-- test
    |-- images
    `-- labels
```

## Annotation Format

Annotations follow the standard YOLO object detection format:

```text
class_id x_center y_center width height
```

- `class_id = 0` corresponds to `vein`
- Coordinates are normalized to image width and height

## Class Definition

```text
0 vein
```

## Usage

This repository is intended to be used directly with Ultralytics YOLO or other frameworks that support YOLO-style datasets.

### Clone the dataset

This repository uses Git LFS for image files.

```bash
git lfs install
git clone <your-repo-url>
cd mcv-us-dataset
git lfs pull
```

### Train with Ultralytics YOLO

```bash
yolo detect train data=data.yaml model=yolov8n.pt imgsz=640 epochs=100
```

## Baseline Result

The current internal baseline reported by the dataset owner is:

- Model: `YOLO11m`
- Precision: `87.4%`

More detailed metrics, training settings, and evaluation scripts can be added in a future update if needed.

## Data Release Statement

- This version contains de-identified ultrasound images and detection annotations only.
- No additional subject-level mapping table or personal metadata is released.
- The dataset split is subject-wise to reduce identity leakage across train, validation, and test sets.
- If an ethics approval number or consent statement is available later, it can be added to a future update in the `Ethics` section.

## Ethics

The dataset is released under the assumption that all images have been properly de-identified and are eligible for public release by the data owner.

## Citation

If you use this dataset in academic work, please cite this repository. If a paper or DOI is released later, replace the repository citation with the formal citation.

```bibtex
@misc{mcv_us_dataset,
  title        = {MCV-US Dataset: Median Cubital Vein Ultrasound Dataset},
  author       = {Chen, Youjiang},
  year         = {2026},
  howpublished = {\url{https://github.com/cyj800/mcv-us-dataset}}
}
```

## Chinese Summary

`MCV-US Dataset` 是一个用于肘正中静脉目标检测的超声数据集，包含 `1566` 张去标识化图像，按照人员级别进行 `8:1:1` 划分，标注格式为 YOLO，类别为单类 `vein`。
