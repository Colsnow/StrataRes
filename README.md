# StrataRes

**StrataRes: Stratified Supervision for Detail-Preserving Adverse-Weather Image Restoration**

Official repository for **StrataRes**, an adverse-weather image restoration framework designed for downstream semantic segmentation. During training, StrataRes learns from clear references of the same scene captured at different times through stratified supervision. At inference, it requires only a single adverse-weather image, with no reference photograph or segmentation teacher needed.

![StrataRes training and inference framework](figs/fig_main.png)

## Overview

Cross-time clear references can reveal obscured scene structure, but they also show traffic objects that have moved and misalign with the current frame. Applying uniform reference supervision either discards useful class cues or reinforces misplaced colors. StrataRes separates *match reliability* from *scene region* and assigns different supervision accordingly:

- **Reference Alignment and Stratification (RAS)** aligns clear references with frozen dense matching, estimates geometric correspondence reliability, and separates scene regions so that aligned references constrain structure and daytime appearance only where matches are reliable.
- **Reliability-Extended Stratified Semantic Distillation (RESSD)** uses frozen segmentation teachers to supply class distributions on weakly matched ground and static surfaces, strengthening semantic supervision without increasing the weight of uncertain reference colors.
- **Weather-Aware Stratified Detail Preservation (WSDP)** draws detail supervision from the current frame, retaining faint contours in fog and at night and constraining texture changes in rain and snow.

## Main Results

Mean segmentation mIoU (%) on the ACDC held-out test split (202 images) and the MUSES validation set (200 images), averaged over three frozen, non-teacher evaluation segmenters (SegFormer-B5, Mask2Former-Swin-L, and Mask2Former-Swin-T). Segmenters are never retrained on restored images.

| Method | ACDC mIoU (%) | MUSES mIoU (%) |
| --- | ---: | ---: |
| Input (adverse images) | 50.30 | 39.87 |
| Restormer | 48.19 | 35.54 |
| PromptIR | 48.20 | 33.89 |
| MoCE-IR | 49.00 | 35.79 |
| AllWeatherNet | 50.61 | 40.86 |
| **StrataRes** | **51.18 (+0.88)** | **41.12 (+1.25)** |

*Values for StrataRes are means over three training runs. Locally trained baselines use checkpoints selected on the ACDC development split. Values in parentheses indicate gains over the unprocessed input in mIoU points.*

### Highlights

- Reaches mean mIoU of 51.18 on ACDC and 41.12 on MUSES, beating compared restorers.
- Night mIoU gains over input reach 3.22 points on MUSES and 2.28 on ACDC.
- Train IoU rises by 9.58 points on ACDC and person IoU by 5.41 on MUSES over input.
- The detail loss reduces gradient attenuation by 51.4% on ACDC and 69.8% on MUSES.
- Runs at 37.57 ms per frame (512 x 288) on an NVIDIA A100, 4.9 to 5.2 times faster than Restormer and PromptIR.

![Restoration and segmentation comparison](figs/fig_qualitative.png)

## Code Availability

Training and evaluation source code and pretrained model weights will be released in this repository after paper acceptance. Until then, `train.py` and `test.py` are placeholders.

## Citation

If you find this work useful, please cite:

```bibtex
@article{wang2026stratares,
  title   = {StrataRes: Stratified Supervision for Detail-Preserving Adverse-Weather Image Restoration},
  author  = {Wang, Junhan and Cui, Guangmang and Huang, Yucheng and Zhao, Jufeng and Hua, Weiping and Huang, Guangyu and Chen, Long},
  year    = {2026},
  note    = {Manuscript under review}
}
```

## License

This project is licensed under the terms in [LICENSE](LICENSE).
