# Weed Mapping for Saguna Rice

Weed segmentation from ordinary phone video of zero-till (Saguna method) rice fields, turned into a spray map and tested on a simulated sprayer.

> **Status:** 🚧 In progress (early stage). Results will be added as experiments complete.

## Problem
Rice farmers using the zero-till Saguna Rice Technique (SRT) spray weedicide across the whole field. Spraying only where weeds actually grow would cut cost and chemical use, but existing precision-spraying research relies on drones most smallholder farmers don't have.

## Builds on
G. Pandey, Y. Borade, H. Sharma, S. Kannaiyan, *"Agricultural Assessment using Aerial-Imagery Data with Deep Convolution Network and Prescription Map Algorithm for Optimized Spraying Path,"* International Journal of Applied Mathematics, Vol. 38, No. 7s, 2025.

That work segments weeds in **drone** images and plans UAV spraying paths. This project extends it to:

| | Original work | This project |
|---|---|---|
| Crop | Field crops (drone survey) | Saguna-method rice |
| Input | Drone imagery | Phone video, walking the field |
| Model | Segmentation on a workstation | Quantised model, runs offline on a phone |
| Output | UAV prescription map | Weed-density map + spray guidance in Marathi, plus a simulated sprayer |

## Pipeline
```
Phone video → Frame sampling → Weed segmentation (DeepLabV3+) → Weed-density grid → Spray map
                                                                                  └→ PyBullet sprayer simulation
```

## Simulation
A sprayer in PyBullet follows coverage paths over the weed map and sprays only weed cells. Compared paths:
- Lawnmower (full coverage)
- Priority-based (densest weed patches first)
- TSP-based (shortest route through all weed patches)

Metrics: area sprayed, path length, weed coverage.

## Tech stack
PyTorch · DeepLabV3+ · OpenCV · ONNX / INT8 quantisation · PyBullet · Python

## Roadmap
- [ ] Reproduce the baseline segmentation on a public weed dataset
- [ ] Collect and label phone images of Saguna rice fields
- [ ] Domain adaptation: drone → phone, other crops → rice
- [ ] Weed-density grid and spray map
- [ ] PyBullet sprayer with three coverage planners
- [ ] Quantised on-device model
- [ ] Marathi guidance output

## Results
_To be added._

## Author
**Yashraj Chaudhari** · [LinkedIn](https://www.linkedin.com/in/yashraj-b-chaudhari-/) · [GitHub](https://github.com/Yashraj-Chaudhari)
