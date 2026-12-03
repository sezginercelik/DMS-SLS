# DMS-SLS (Denoised Multi-Scale SAR Ship–Land Dataset)

**DMS-SLS** is a Synthetic Aperture Radar (SAR) dataset with polygon instance annotations for two classes, **ship** and **land**, distributed in COCO format (YOLO segmentation labels are included). The official split is **region-disjoint, deduplicated and difficulty-balanced**: no geographic scene appears in more than one of train, validation and test, every image occurs once, and validation and test match the training data in coastal share, object density and ship size.

All numbers below are computed directly from the annotation files; the raw values are in [`assets/stats.json`](assets/stats.json).

---

## Contents

| Folder | Splits | Purpose |
|---|---|---|
| `data/dms-sls_split_region` | train / val / test (+ test_inshore, test_offshore) | **Official split**, use this for training and evaluation |
| `data/dms_sls` | train / test (+ test_inshore, test_offshore) | Source release: all 9,113 chips, including duplicates, with the earlier random split |

---

## Overview

| Property | Value |
|---|---|
| Images | 8,084 SAR chips, 800 × 800 px (9,113 in the source release, 1,029 duplicates removed) |
| Classes | `land` (id 1), `ship` (id 2) |
| Instances | 2,096 land, 21,849 ship |
| Annotation | One polygon per instance, with `bbox` and `area`, COCO JSON; YOLO polygon labels |
| Geographic coverage | 100 independent scene groups |

### Pixel distribution (rasterised polygons)

| Split | Background | Land | Ship |
|---|---|---|---|
| Train | 95.378 % | 4.594 % | 0.028 % |
| Val | 97.531 % | 2.430 % | 0.040 % |
| Test | 94.806 % | 5.168 % | 0.026 % |

Ships occupy less than 0.04 % of all pixels, so the segmentation task is extremely foreground-sparse.

---

## Region-disjoint split

### Why a region-disjoint split?

The chips are cut from large SAR scenes, and many scenes were acquired more than once over the same area. A random image-level split therefore places tiles of the same coastline, the same harbour and sometimes the very same pixels in both training and test sets. In the earlier random split (`dms_sls`):

- all 106 regions that appear in test also appear in train, so every test image comes from an area the model has already seen;
- 237 of the 1,367 test images (17.3 %) are pixel-identical to a training image;
- 440 test images (32.2 %) have the same region and tile coordinates as a training image, i.e. the same location imaged in another version or on another date.

Under such a split a model can score well by recognising familiar coastlines, harbour layouts and clutter patterns rather than by detecting ships, so test accuracy overstates real performance. In practice a SAR detector is applied to areas it was not trained on. Keeping every scene group inside a single split makes the test set measure **generalisation to unseen geographic areas**. The separate validation split from different regions allows hyper-parameters and checkpoints to be chosen without touching the test regions.

### Method

1. **Scene grouping.** Author regions (from the filename, `{hash}-{Region}…`) were merged into one group whenever there was evidence that they show the same place or scene:
   - normalised names (spelling variants such as `Exetter`/`Exeter`, `Calias`/`Calais`, version and `New` suffixes, digits; the unnamed `img…` tiles form one scene);
   - pixel-identical files;
   - identical tile coordinates with a pixel correlation of at least 0.8;
   - SIFT + RANSAC feature matches between land tiles.

   Four further links were added after an independent cross-check. `Zeeland` ↔ `Zierikzee` and `Bremerhaven` ↔ `EnglishChannel` contain the same offshore wind farm at identical tile coordinates. `York` ↔ `Durham` and `Dunkirk` ↔ `Calais`/`Canterbury` contain tiles in which the same ships appear at the same pixel positions, i.e. the same acquisition. This gives **100 independent scene groups**.
2. **Deduplication.** 1,029 images were removed: 974 pixel-identical copies and 55 near-identical copies of the same scene (thumbnail correlation ≥ 0.90) that could not be shown to differ in content. 21 further near-identical candidates were kept, because their ships differ (ships labelled in one copy are not visible in the other), so they are acquisitions from different dates rather than copies. Kept copy: the highest `_vN` within a series, otherwise the one with more annotations, then the file name. The removed copies and their annotations are kept in [`duplicates/`](data/dms-sls_split_region/duplicates).
3. **Balancing.** Groups were assigned to train / val / test (target 70 / 10 / 20 %) by simulated annealing, so that val and test match the whole pool in inshore/offshore ratio, ships and land instances per image, ship-size bins, coastal-ship ratio (ship centre ≤ 30 px from land) and land-size bins. Groups larger than 25 % of the test target are kept in train.
4. **Test is divided into inshore and offshore.** A test image goes to `test_inshore` if it contains at least one land instance, and to `test_offshore` otherwise. The two subsets are disjoint and together make up `test`.

### Balance

| Metric | Train | Val | Test |
|---|---|---|---|
| Share of images | 69.4 % | 12.4 % | 18.2 % |
| Images containing land | 11.5 % | 8.2 % | 11.6 % |
| Ships per image | 2.62 | 3.63 | 2.39 |
| Coastal ships (≤ 30 px from land) | 6.6 % | 4.6 % | 7.2 % |
| Ships < 10 px² | 20.5 % | 21.0 % | 20.0 % |
| Ships 10–32 px² | 32.4 % | 30.6 % | 30.9 % |

Test closely follows train on every metric. Val contains a large offshore wind-farm scene and is therefore denser.

### Verification

- Every kept image and its annotations are byte-identical to the source release; kept + removed images = all 9,113 source images.
- Image IDs, annotation IDs and filenames are unique and disjoint across splits; no pixel-identical image remains.
- No normalised region name occurs in more than one split.
- Among tiles with pixel std ≥ 8, no image pair across splits has a thumbnail correlation above 0.93, and none has the same tile coordinates with a correlation of 0.75 or more.
- Most tiles (about 89 %) are near-featureless open sea, where thumbnail correlation is not informative. For these, a label-independent test was used: for every cross-split pair with the same tile coordinates, it checks whether the ships of one image are visible at the same pixels of the other. No cross-split pair with six or more ships shares its content, and the remaining single matches occur at the chance rate (0.07 %).
- YOLO label files match the COCO annotations image by image.

**Limitation.** Both similarity tests compare tiles at the same position or by global appearance. Overlapping scenes cropped on a shifted tile grid would not be detected.

![Split composition](assets/graphs/split_composition.png)

### Statistics

| Split | Images | Scene groups | Land | Ship | Max objects / image | Ships inside a land box |
|---|---|---|---|---|---|---|
| Train | 5,612 (69.4 %) | 55 | 1,486 | 14,702 | 128 | 8.6 % |
| Val | 1,004 (12.4 %) | 21 | 187 | 3,643 | 81 | 5.8 % |
| Test | 1,468 (18.2 %) | 24 | 423 | 3,504 | 68 | 8.0 % |
| ├ Test inshore | 171 | | 423 | 368 | 68 | 76.4 % |
| └ Test offshore | 1,297 | | 0 | 3,136 | 54 | 0 % |

**Val regions:** Alexandroupoli, Canakkale, Coloane, Crotone, Durham, Grena, Holland, Livarno, Lorient, Monaco, Netherlands, Ordu, Peloponnese, Petraege, Port, Roma, Sado, Sardinia, Sarrari, St Just, Tangier, Tarragona, Waterford, York, Zeeland, Zierikzee.

**Test regions:** Alotau, Brest, Bude, Courland, Finike, Freeport, Ibuski, Kalamata, Kaliningrad, Krong Koh Kong, Marmaris, Mugla, Norwich, Reggio, Rodos, Rostock, Samsun, Sheringham, Skanelan, Stockholm, Sylt, Tulcea, Turku, Varna.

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

**Ships are tiny.** Every ship instance falls into the COCO *small* category (area < 32²). The median polygon area is 29.5 px², about 5.4 px on a side. The mean bounding box is 6.7 × 11.0 px, and 20.5 % of ships are smaller than 10 px².

![Ship size distribution](assets/graphs/ship_size_distribution.png)

**Dense scenes.** Up to 128 objects occur in a single image, and 4 images exceed 100 objects. COCO evaluation with the default `maxDets=100` therefore under-counts recall; use `maxDets` of at least 300.

![Objects per image](assets/graphs/objects_per_image.png)

**Inter-annotation agreement.** In the source release, none of the 974 pixel-identical copies has the same annotation as its twin; each carries an independent second annotation. Between the two versions of the same chip, the mean mask IoU is 0.97 for land but only 0.71 for ships, and 227 duplicate pairs disagree on the number of ships. This is a useful reference for the label noise on ships. The alternative annotations are provided in `duplicates/duplicates_dropped_annotations.json`.

**Small inshore subset.** `test_inshore` has 171 images, so inshore results have a larger variance than offshore results. Report both subsets separately.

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
│   ├── annotations/  train, val, test, test_inshore, test_offshore (.json, COCO)
│   ├── images/       train/, val/, test/, test_inshore/, test_offshore/
│   ├── labels/       same folders, YOLO segmentation .txt
│   ├── duplicates/   duplicates.csv, duplicates_dropped_annotations.json
│   └── data.yaml     YOLO config
└── dms_sls/                      # source release (earlier random split)
    ├── annotations/  train, test, test_inshore, test_offshore (.json)
    └── images/       train/, test/, test_inshore/, test_offshore/
```

`test_inshore` and `test_offshore` are subsets of `test`. Their images are also stored under their own folders.

## Annotation format

**COCO** (`annotations/*.json`):

```json
{
  "images":      [{"id": 16, "file_name": "309c9ac2-Brest2024New_v2_15200_22400_out.jpg", "width": 800, "height": 800}],
  "annotations": [{"id": 63, "image_id": 16, "category_id": 1, "iscrowd": 0,
                   "segmentation": [[x1, y1, x2, y2, ...]], "bbox": [x, y, w, h], "area": 7121.3}],
  "categories":  [{"id": 1, "name": "land"}, {"id": 2, "name": "ship"}]
}
```

**YOLO** (`labels/*.txt`): one line per instance, `class x1 y1 x2 y2 …` with normalised polygon coordinates; class `0` = land, `1` = ship.

Filenames follow `{hash}-{Region}[2024][New]_v{version}_{x}_{y}_out.jpg`, where `x, y` is the tile offset within the source scene.

## Recommended protocol

- Train on `train` and tune hyper-parameters / select checkpoints on `val` only.
- Report results on `test`, and separately on `test_inshore` and `test_offshore`.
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

*Last updated: December 2026*
