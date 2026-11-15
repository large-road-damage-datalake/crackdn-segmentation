# CrackDN

## Overview

CrackDN (`SematicSeg_Dataset` subset of `CrackDataset_DL_HY`, released by the Wei Li Research Team at Chang'an University) is a pixel-level pavement crack segmentation dataset collected in China.

- Task: segmentation
- Images: 468
- Annotations: 2285
- Classes: 1 (crack)
- Annotation format: paired PNG masks

The `SematicSeg_Dataset` release contains 468 matched image-mask pairs (`1280x960`), plus 2 additional `.jpg`/`.png` pairs (`29407` and `32791`) placed inside the `Labels/` folder rather than `Original Image/`.

## Source Dataset

- Name: CrackDataset_DL_HY (SematicSeg_Dataset)
- Source URL: https://github.com/juhuyan/CrackDataset_DL_HY/tree/master/SematicSeg_Dataset
- Paper URL: https://onlinelibrary.wiley.com/doi/abs/10.1002/stc.2551
- Paper DOI: 10.1002/stc.2551

## Authors

- Ju Huyan
- Wei Li
- Susan Tighe
- Zhengchao Xu
- Junzhi Zhai

## License

Non-commercial research use only (as stated by source project context).

## Repository Links

- Package repo: https://github.com/large-road-damage-datalake/crackdn-segmentation
- Source dataset: https://github.com/juhuyan/CrackDataset_DL_HY/tree/master/SematicSeg_Dataset

## Package Contents

- METADATA.json
- stats/
- visualizations/
- ABSTRACT.md
- SUMMARY.md
- CITATION.bib
- CITATION.md
- DOWNLOAD.md
- LICENSE.md
