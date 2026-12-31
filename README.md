# Faster Virtual Points for 3D Car Detection (ENet + VirConv-L)

Code for my master's thesis at Shahid Beheshti University (October 2023):
**"Improving the Performance of 3D Object Detection in Self-Driving Cars Using Sensor Fusion"**

**The question:** VirConv finds cars using LiDAR points plus "virtual points" made by a depth completion model (PENet). Does the detector really need the slow last step of PENet?

**The answer:** On KITTI cars, no. Without that step, accuracy stays about the same and the depth step is much faster.

## How it works

```mermaid
flowchart LR
    A[Camera image] --> C[ENet<br/>depth completion]
    B[LiDAR points] --> C
    C --> X["CSPN++ refinement<br/>(removed)"]:::removed
    C --> D[Dense depth map]
    D --> E[Virtual points]
    E --> F[VirConv-L<br/>3D detector]
    B --> F
    F --> G[3D car boxes]
    classDef removed stroke-dasharray: 5 5,opacity:0.6
```

1. PENet = ENet (the backbone) + CSPN++ (a refinement step).
2. VirConv already drops most virtual points and handles the noise in the rest.
3. So the fine details added by CSPN++ may not matter for detection. This project tests that by using ENet alone.

## What is mine and what is not

This is a small study built on other people's work.

- **VirConv** (the detector) is by Wu et al., CVPR 2023. Almost all the code here comes from [their repo](https://github.com/hailanyi/VirConv).
- **PENet and ENet** (the depth models) are by Hu et al., ICRA 2021. ENet is **not** a new model from this project. It comes from [their repo](https://github.com/JUGGHM/PENet_ICRA2021).
- **My part** is testing ENet instead of PENet inside the VirConv-L pipeline, and comparing the detection results.

## Results

KITTI **validation** split, **car** class only.

**3D AP (R40), higher is better**

| Depth model | Easy | Moderate | Hard |
|---|:---:|:---:|:---:|
| PENet (original) | 93.14 | 88.24 | 85.65 |
| ENet (this project) | 93.23 | 88.30 | 85.70 |

**Recall at different IoU thresholds**

| Depth model | 0.3 | 0.5 | 0.7 |
|---|:---:|:---:|:---:|
| PENet (original) | 0.958 | 0.953 | 0.870 |
| ENet (this project) | 0.958 | 0.953 | 0.870 |

The differences are smaller than the normal change between training epochs. Read this as "same accuracy", not "better accuracy".

**Time for the depth step, per frame**

| Depth model | Time |
|---|:---:|
| PENet | 0.161 s |
| ENet | 0.064 s |

These times were measured by the PENet authors, not by me ([source](https://github.com/JUGGHM/PENet_ICRA2021)). ENet is about 2.5 times faster.

> **Correction to the thesis.** The thesis uses 0.032 s for PENet and 0.019 s for ENet, and reports an 11% faster pipeline. These match the times first published for PENet. Its authors later explained that those times were too low, because the GPU was not synchronized before reading the clock. The thesis also uses 92 ms for VirConv-L, but the VirConv paper gives 56 ms for VirConv-L and 92 ms for VirConv-T. Please do not cite the 11% number.

## Limits

- One dataset (KITTI), one class (car), one detector (VirConv-L).
- The full pipeline has not been timed again with correct GPU synchronization.

## How to run

### 1. Install

Follow the environment steps in the [VirConv README](https://github.com/hailanyi/VirConv) (PyTorch 1.8.1 and spconv). The compiled files in this repo are for Python 3.8 on Linux. Then, from the root of this repo:

```bash
pip install -r requirements.txt
python setup.py develop
```

### 2. Prepare the data

Download the [KITTI 3D object detection](http://www.cvlibs.net/datasets/kitti/eval_object.php?obj_benchmark=3d) dataset and put it in `data/kitti`, as shown in the VirConv README.

Then open `tools/cfgs/dataset_configs/kitti_dataset.yaml` and change `DATA_PATH`. It now points to a folder on my old computer:

```yaml
DATA_PATH: '../data/kitti'
```

### 3. Make the virtual points with ENet

Download the ENet weights from the [PENet repo](https://github.com/JUGGHM/PENet_ICRA2021#trained-models) and save them as `tools/PENet/e.pth.tar`. Then run:

```bash
cd tools/PENet
python3 main.py -n e -e e.pth.tar --detpath ../../data/kitti/training
python3 main.py -n e -e e.pth.tar --detpath ../../data/kitti/testing
```

> **Important:** the default model in the code is PENet, so you need **both** `-n e` and `-e e.pth.tar`. If the weights are missing or do not match the model, the script does not stop, and the depth maps will be wrong.

To get the PENet baseline, use `-n pe -e pe.pth.tar`. Both models write to the same `velodyne_depth` folder, so rename the first output before you run the second.

### 4. Create the dataset info files

From the root of this repo:

```bash
python3 -m pcdet.datasets.kitti.kitti_dataset_mm create_kitti_infos tools/cfgs/dataset_configs/kitti_dataset.yaml
```

### 5. Train and test

```bash
cd tools
python3 train.py --cfg_file cfgs/models/kitti/VirConv-L.yaml
python3 test.py --cfg_file cfgs/models/kitti/VirConv-L.yaml --ckpt PATH_TO_CHECKPOINT
```

## Changes from the original VirConv code

| File | Change |
|---|---|
| `tools/cfgs/dataset_configs/kitti_dataset.yaml` | Local data path |
| `tools/train.py` | Default config is VirConv-L, and it prints if CUDA is available |
| `tools/cfgs/models/kitti/VirConv-T.yaml` | Batch size 1 instead of 2 |
| `pcdet/datasets/kitti/kitti_dataset.py` | Reads labels from `label_2_semi` instead of `label_2` |
| `tools/creat_semi_dataset.py` | Files are not sorted |
| `requirements.txt` | The PyTorch line is commented out |
| `tools/demo.py` | Added |

The model code is not changed. ENet is chosen with the `-n e` option, which was already in the PENet code.

## Licence

This repo is based on VirConv and uses the same [Apache 2.0 licence](LICENSE). The code in `tools/PENet` has its own [MIT licence](tools/PENet/LICENSE).

## Citation

If you use this code, please cite the original papers:

```bibtex
@inproceedings{VirConv,
  title={Virtual Sparse Convolution for Multimodal 3D Object Detection},
  author={Wu, Hai and Wen, Chenglu and Shi, Shaoshuai and Li, Xin and Wang, Cheng},
  booktitle={CVPR},
  year={2023}
}

@inproceedings{hu2020PENet,
  title={Towards Precise and Efficient Image Guided Depth Completion},
  author={Hu, Mu and Wang, Shuling and Li, Bin and Ning, Shiyu and Fan, Li and Gong, Xiaojin},
  booktitle={ICRA},
  year={2021}
}
```

Thanks also to [OpenPCDet](https://github.com/open-mmlab/OpenPCDet), [TED](https://github.com/hailanyi/TED), [CasA](https://github.com/hailanyi/CasA) and [SFD](https://github.com/LittlePey/SFD), which VirConv builds on.

## Contact

Mahdi Mohseni, [@MahdiMohseni0033](https://github.com/MahdiMohseni0033)
