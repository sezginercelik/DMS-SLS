# DMS-SLS (Denoised Multi-Scale SAR Ship–Land Dataset)

**DMS-SLS** is a Synthetic Aperture Radar (SAR) dataset with polygon instance annotations for two classes, **ship** and **land**, distributed in COCO format. The dataset uses a **region-disjoint split**: no geographic region, and no scene acquired over the same area, appears in more than one of train, validation and test.

All numbers below are computed directly from the annotation files; the raw values are in [`assets/stats.json`](assets/stats.json).

---

## Contents

| Folder | Splits | Purpose |
|---|---|---|
| `data/dms-sls_split_region` | train / val / test (+ test_inshore, test_offshore) | **Official split**, use this for training and evaluation |
| `data/dms_sls` | train / test (+ test_inshore, test_offshore) | Source annotations with the earlier random split |

---

## Overview

| Property | Value |
|---|---|
| Images | 9,113 SAR chips, 800 × 800 px |
| Classes | `land` (id 1), `ship` (id 2) |
| Instances | 2,668 land, 23,955 ship |
| Annotation | One polygon per instance, with `bbox` and `area`, COCO JSON |
| Geographic coverage | 115 normalised region names in 99 independent groups |

### Pixel distribution (rasterised polygons)

| Split | Background | Land | Ship |
|---|---|---|---|
| Train | 94.632 % | 5.340 % | 0.028 % |
| Val | 96.060 % | 3.915 % | 0.025 % |
| Test | 94.794 % | 5.178 % | 0.029 % |

Ships occupy less than 0.03 % of all pixels, so the segmentation task is extremely foreground-sparse.

---

## Region-disjoint split

### Why a region-disjoint split?

The chips are cut from large SAR scenes, and many scenes were acquired more than once over the same area. A random image-level split therefore places tiles of the same coastline, the same harbour and sometimes the very same pixels in both training and test sets. In the earlier random split (`dms_sls`):

- all 106 regions that appear in test also appear in train, so every test image comes from an area the model has already seen;
- 237 of the 1,367 test images (17.3 %) are pixel-identical to a training image;
- 440 test images (32.2 %) have the same region and tile coordinates as a training image, i.e. the same location imaged in another version or on another date.

Under such a split a model can score well by recognising familiar coastlines, harbour layouts and clutter patterns rather than by detecting ships, so test accuracy overstates real performance. In practice a SAR detector is applied to areas it was not trained on. Keeping every region, and every group of regions that share imagery, inside a single split makes the test set measure **generalisation to unseen geographic areas**. The separate validation split from different regions allows hyper-parameters and checkpoints to be chosen without touching the test regions.

### Method

1. **Region names are normalised.** The region token is taken from the filename (`{hash}-{Region}…`), lower-cased, stripped of `2024`, `New` and numeric suffixes, and known misspellings are corrected (`exetter→exeter`, `calias→calais`, `plymonth→plymouth`, `stdavis/stdavids→stdavid`). This gives 115 regions.
2. **Regions that share imagery are linked.** Two regions are put in the same group if any of the following holds:
   - they contain a pixel-identical image;
   - two of their images have a normalised cross-correlation above 0.93 (computed on 64 × 64 thumbnails);
   - two of their images have the same tile coordinates and a correlation of at least 0.75, which indicates the same area imaged on a different date.

   Two further links were added manually. Bruges ↔ Calais was confirmed by visual inspection. Denmark ↔ EnglishChannel was merged as a precaution, because a few near-featureless open-sea tiles of the two regions share tile coordinates and may come from the same acquisition. The result is 99 independent groups.
3. **Groups are assigned to splits.** Whole groups are assigned to train / val / test with a fixed seed (42). The assignment targets 70 / 10 / 20 % of images while keeping the share of land-containing images in val and test close to the overall share.
4. **Test is divided into inshore and offshore.** A test image goes to `test_inshore` if it contains at least one land instance, and to `test_offshore` otherwise. The two subsets are disjoint and together make up `test`.

### Verification

- Image IDs, annotation IDs and filenames are unique and disjoint across splits.
- No normalised region and no raw region name occurs in more than one split.
- No pixel-identical image crosses splits.
- Among tiles with pixel std ≥ 8, no image pair across splits has the same tile coordinates and correlation above 0.75.
- All same-coordinate tiles shared by EnglishChannel, Bruges and Denmark lie in train.
- The four cross-split pairs with correlation above 0.85 were inspected visually; all show different coastlines.
- Every image and annotation of the source release is present exactly once, with identical pixels and identical polygons.

**Limitation.** Similarity is measured on downscaled thumbnails. Tiles that are almost featureless open sea (pixel std < 8) cannot be compared reliably and were excluded from the automatic similarity check.

![Split composition](assets/graphs/split_composition.png)

### Statistics

| Split | Images | Region groups | Land | Ship | Max objects / image | Ships inside a land box |
|---|---|---|---|---|---|---|
| Train | 6,354 (69.7 %) | 57 | 1,664 | 17,140 | 128 | 5.3 % |
| Val | 927 (10.2 %) | 24 | 477 | 2,355 | 111 | 19.6 % |
| Test | 1,832 (20.1 %) | 18 | 527 | 4,460 | 54 | 15.8 % |
| ├ Test inshore | 239 | | 527 | 1,093 | 54 | 64.4 % |
| └ Test offshore | 1,593 | | 0 | 3,367 | 50 | 0 % |

**Val regions:** Adana, Antakya, Bangkok, Cam Pha, Crotone, Finike, Gotlands, Hartland, Krong Koh Kong, Lorient, Marmaris, Melilla, Mersin, Netherlands, Norrköping, Ordu, Peloponnese, Salina, Silifke, Sinop, Stockholm, Tangier, Tulcea, Varna, Yevpatoriya, Zhanjiang.

**Test regions:** Alotau, Coloane, Copenhagen, Ege, Exeter, Grenå, Holland, Ibusuki, Istanbul, Kalamata, Karadeniz, Lisbon, Monaco, Moudros, On İki Ada, Preston, Sevastopol, Słupsk, Southampton, Swansea, Waterford, and a set of unnamed scenes (`img…` filenames).

![Test subsets](assets/graphs/test_subsets.png)

### Earlier random split (`dms_sls`), for reference

| Split | Images | Land | Ship |
|---|---|---|---|
| Train | 7,746 | 2,179 | 20,447 |
| Test | 1,367 | 489 | 3,508 |
| ├ Test inshore | 182 | 489 | 616 |
| └ Test offshore | 1,185 | 0 | 2,892 |

---

## Dataset characteristics to be aware of

**Ships are tiny.** Every ship instance falls into the COCO *small* category (area < 32²). The median polygon area is 29 px², about 5.4 px on a side. The mean bounding box is 6.7 × 10.9 px, and 21.1 % of ships are smaller than 10 px².

![Ship size distribution](assets/graphs/ship_size_distribution.png)

**Dense scenes.** Up to 128 objects occur in a single image, and 5 images exceed 100 objects. COCO evaluation with the default `maxDets=100` therefore under-counts recall; use `maxDets` of at least 300.

![Objects per image](assets/graphs/objects_per_image.png)

**Duplicate chips inside splits.** Some tiles are released in several versions (`_v1`, `_v2`, …) with identical pixels. Train contains 583 duplicate groups (1,178 images; 5,759 unique images), val 59 groups (119 images; 867 unique) and test 319 groups (638 images; 1,513 unique). Duplicates never cross splits, but they should be taken into account when sub-sampling or reporting per-image statistics.

**Harbour scenes.** The share of ships lying inside a land bounding box (port and harbour scenes) differs between splits: 5.3 % in train, 19.6 % in val and 15.8 % in test. We recommend reporting `test_inshore` and `test_offshore` separately.

---

## Sample annotations

*Green polygon/box = land, orange polygon/box = ship.*

**Train**
<table><tr>
<td><img src="assets/samples/train_1.jpg" width="280"/></td>
<td><img src="assets/samples/train_2.jpg" width="280"/></td>
<td><img src="assets/samples/train_3.jpg" width="280"/></td>
</tr></table>

**Val**
<table><tr>
<td><img src="assets/samples/val_1.jpg" width="280"/></td>
<td><img src="assets/samples/val_2.jpg" width="280"/></td>
<td><img src="assets/samples/val_3.jpg" width="280"/></td>
</tr></table>

**Test** (general, single land object, offshore)
<table><tr>
<td><img src="assets/samples/test_1.jpg" width="280"/></td>
<td><img src="assets/samples/test_2.jpg" width="280"/></td>
<td><img src="assets/samples/test_3.jpg" width="280"/></td>
</tr></table>

**Test inshore**
<table><tr>
<td><img src="assets/samples/test_inshore_1.jpg" width="280"/></td>
<td><img src="assets/samples/test_inshore_2.jpg" width="280"/></td>
<td><img src="assets/samples/test_inshore_3.jpg" width="280"/></td>
</tr></table>

**Test offshore**
<table><tr>
<td><img src="assets/samples/test_offshore_1.jpg" width="280"/></td>
<td><img src="assets/samples/test_offshore_2.jpg" width="280"/></td>
<td><img src="assets/samples/test_offshore_3.jpg" width="280"/></td>
</tr></table>

---

## Directory structure

```
data/
├── dms-sls_split_region/         # official split
│   ├── annotations/  train, val, test, test_inshore, test_offshore (.json)
│   └── images/       train/, val/, test/, test_inshore/, test_offshore/
└── dms_sls/                      # source annotations (earlier random split)
    ├── annotations/  train, test, test_inshore, test_offshore (.json)
    └── images/       train/, test/, test_inshore/, test_offshore/
```

`test_inshore` and `test_offshore` are subsets of `test`. Their images are also stored under their own folders.

## Annotation format

```json
{
  "images":      [{"id": 1, "file_name": "c51c5224-Dublin2024New_v2_15200_14400_out.jpg", "width": 800, "height": 800}],
  "annotations": [{"id": 1, "image_id": 1, "category_id": 2,
                   "segmentation": [[x1, y1, x2, y2, ...]], "bbox": [x, y, w, h], "area": 31.5}],
  "categories":  [{"id": 1, "name": "land"}, {"id": 2, "name": "ship"}]
}
```

Filenames follow `{hash}-{Region}[2024][New]_v{version}_{x}_{y}_out.jpg`, where `x, y` is the tile offset within the source scene.

## Recommended protocol

- Train on `train.json` and tune hyper-parameters / select checkpoints on `val.json` only.
- Report results on `test.json`, and separately on `test_inshore.json` and `test_offshore.json`.
- Evaluate with COCO metrics, setting `maxDets` to at least 300; AP_small is the most informative metric here.
- When comparing with prior work that used the earlier random split (`dms_sls`), state which split was used.

---

## Citation

If you use this dataset, please cite:

```bibtex
@inproceedings{hanbay2024noise,
  title     = {Noise Reduced SAR Ship Database},
  author    = {Hanbay, K. and {\"U}zen, H. and {\"O}zdemir, T. B. and Er{\c{c}}elik, {\c{C}}.},
  booktitle = {2024 8th International Artificial Intelligence and Data Processing Symposium (IDAP)},
  pages     = {1--6},
  year      = {2024},
  publisher = {IEEE},
  doi       = {10.1109/IDAP64064.2024.10710785}
}

@inproceedings{ercelik2025ship,
  title     = {Ship Detection in SAR Images Using CLAHE-Enhanced YOLOv8x},
  author    = {Er{\c{c}}elik, {\c{C}}. and Hanbay, K. and {\"O}zbek, H. C.},
  booktitle = {2025 9th International Artificial Intelligence and Data Processing Symposium (IDAP)},
  pages     = {1--5},
  year      = {2025},
  publisher = {IEEE},
  doi       = {10.1109/IDAP68205.2025.11222185}
}

@article{hanbay2026channel,
  title     = {Channel-boosted multi-scale R-CNN for accurate and real-time ship and land detection in complex SAR scenes},
  author    = {Hanbay, K. and Alperen {\"O}z{\c{c}}elik, S. T. and Alt{\i}n, M. and {\"U}zen, H.},
  journal   = {Measurement},
  volume    = {264},
  pages     = {120264},
  year      = {2026},
  publisher = {Elsevier},
  doi       = {10.1016/j.measurement.2025.120264}
}
```

*Last updated: November 2026*
