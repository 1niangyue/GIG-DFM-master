# GIG-DFM

**GIG-DFM** (Geometry-Information Guided Difference Fusion Module) is a plug-in module for detecting changes in 3D point clouds captured at two different times.

Siamese networks can miss changes to small objects such as street signs and produce false positives along building edges. GIG-DFM uses elevation differences between two surveys as a geometric prior to guide how the network fuses feature differences at multiple scales.

![Two encoder branches feed GIG-DFM, and the decoder predicts a change label for each point.](docs/figures/overview.png)

**Figure 1.** GIG-DFM fuses features from corresponding layers of the two encoder branches before decoding.

## Quantitative results

GIG-DFM improved mean IoU over the change classes (mIoU<sub>ch</sub>) for all three backbones on all three datasets. The largest gain was **12.89 percentage points** for Siamese KPConv on SLPCCD.

Each cell shows **baseline → with GIG-DFM** in percent (Tables 3, 6, and 8 of the paper).

| Backbone | Urb3DCD-V2 | HKCD | SLPCCD |
| --- | ---: | ---: | ---: |
| Siamese KPConv | 80.12 → 81.25 | 50.06 → 60.81 | 59.89 → 72.78 |
| Encoder Fusion SiamKPConv | 85.19 → 85.82 | 61.60 → 66.28 | 78.95 → **83.41** |
| PGN3DCD | 86.51 → **88.52** | 67.76 → **69.31** | 72.18 → 74.22 |

### Effect of MSR-Stability on Urb3DCD-V2

MSR-Stability measures the stability of local neighborhoods across the two point clouds at multiple scales. Adding it as an input to PGN3DCD + GIG-DFM raised mIoU<sub>ch</sub> from 88.52% to **89.84%**. The table below shows selected results from Table 4 of the paper, in percent.

| Backbone | GIG-DFM | GIG-DFM + Stability | GIG-DFM + MSR-Stability |
| --- | ---: | ---: | ---: |
| Siamese KPConv | 81.25 | 85.19 | **86.88** |
| Encoder Fusion SiamKPConv | 85.82 | 88.11 | **88.75** |
| PGN3DCD | 88.52 | 88.95 | **89.84** |

## Qualitative results

### Urb3DCD-V2 · Multiclass change detection

![Two input point clouds, ground truth, and PGN3DCD predictions with and without GIG-DFM on Urb3DCD-V2.](docs/figures/urb3dcd-v2.png)

**Figure 3.** In the fourth row, PGN3DCD misses most of the change inside the purple circle on the right. With GIG-DFM, the predicted region closely matches the ground truth.

### HKCD · Urban change detection

![HKCD scenes from 2017 and 2018 with ground truth and Encoder Fusion SiamKPConv predictions. Red ellipses highlight differences.](docs/figures/hkcd.png)

**Figure 4.** In the 2018 point cloud of the middle scene, Encoder Fusion SiamKPConv labels several unchanged areas as changed. GIG-DFM reduces these false positives inside the red ellipses.

### SLPCCD · Small objects in street scenes

![Street scenes from 2016 and 2020. Purple denotes changed points and yellow denotes unchanged points.](docs/figures/slpccd.png)

**Figure 5.** With GIG-DFM, Encoder Fusion SiamKPConv captures changes to small objects such as streetlights and signs more completely. The bottom-right example shows the difference along the lamp post and around its base.

**Code availability**

The source code is not yet publicly available.
