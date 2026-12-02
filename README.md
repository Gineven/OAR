# Observer-Aware Relations (OAR)

**From Scene-Centric to Observer-Centric: Modeling Observer-Aware Relations for 3D Scene Graph Generation**  
**Accepted at AAAI 2027**

Jingjun Sun<sup>∗</sup>, Chaowei Wang<sup>∗</sup>, Zhirui Liu<sup>∗</sup>, Jiaxu Tian, Ming Yang, Yaoxing Wang, Yan Di, and Shan Gao<sup>†</sup>  
<sup>∗</sup> Equal contribution · <sup>†</sup> Corresponding author

[![Project page and video demos](https://img.shields.io/badge/Project_Page_%26_Demos-315C82?style=for-the-badge&logo=github&logoColor=white)](https://oar-predicate.github.io/) [![Paper (PDF)](https://img.shields.io/badge/Paper-PDF-356454?style=for-the-badge&logo=readthedocs&logoColor=white)](https://arxiv.org/pdf/2606.27412) [![arXiv 2606.27412](https://img.shields.io/badge/arXiv-2606.27412-B31B1B?style=for-the-badge&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2606.27412)

**Code release** — We will release the implementation in this repository.

## Overview

![One indoor scene in three observer frames. The directional label changes from right to front to left, while the support relation stays the same.](assets/figures/teaser.png)

A chair is *left of* a desk and *standing on* the floor. Turn the observer frame by 180° and the chair is now *right of* the desk. It is still *standing on* the floor. OAR builds a 3D scene graph from a point cloud by modeling observer-dependent and observer-independent relations in separate graph networks. It combines their features to predict multiple relations for each object pair. [Compare the 90° and 180° observer frames](assets/figures/observer-reorientation.png)

On the 3DSSG predicate classification benchmark, OAR achieves **86.0% R@50 at 0°** and **84.5% at 90°** without frame-reorientation augmentation during training. [Full results (Table 3)](https://arxiv.org/pdf/2606.27412#page=7)

## Environment and installation

We ran the experiments on Linux x86_64 with **Python 3.10.19**, **PyTorch 2.1.2+cu118**, and **CUDA 11.8**. To set up the Python and PyTorch base, run the following from the repository root. Adjust `CUDA_HOME` if your CUDA 11.8 toolkit is installed elsewhere.

```bash
conda create -n oar python=3.10.19 numpy=1.26.4 pip
conda activate oar
export CUDA_HOME=/usr/local/cuda-11.8
python -m pip install --index-url https://download.pytorch.org/whl/cu118 \
  torch==2.1.2 torchvision==0.16.2 torchaudio==2.1.2
```

The full experiment environment is recorded in [experiment.yml](experiment.yml). A fresh `conda env create -n oar -f experiment.yml` encounters conflicting public package requirements on Python 3.10. The pinned OpenCV wheel (`4.13.0.90`) requires NumPy 2 or newer, and `bitsandbytes==0.49.2` requires PyTorch 2.3 or newer. Clean-install validation of the full environment, including the KNN-CUDA and PointNet++ extensions, is pending.

## Data and weights

All paths are relative to the repository root.

| Resource | Files | Local path | Source |
| --- | --- | --- | --- |
| 3DSSG | Relation annotations, class vocabularies, and official train/validation splits | `data/3DSSG_subset/` | [3DSSG dataset](https://3dssg.github.io/) |
| 3RScan | Raw point cloud for each scan | `data/3RScan/<scan_id>/` | [Request 3RScan access](https://waldjohannau.github.io/RIO/) |
| 3RScan registration metadata | `3RScan.json`, `references.txt`, and `rescans.txt` | `data/files/` | [Registration metadata](https://github.com/ShunChengWu/3DSSG/tree/main/files) |
| RI-MAE | Object encoder initialization checkpoint | `object_ckpt/rimae_pretrain_obj_bg_91.6.pth` | Download link pending |

Once the preprocessing script is released, run it from the `oar` environment to align the 3RScan point clouds.

```bash
python -m pip install 'numpy==1.26.4' plyfile
python data_processing/transform_ply.py
```

The download link for the trained OAR checkpoint is pending.

## Cite the preprint

```bibtex
@misc{sun2026oar,
  title         = {From Scene-Centric to Observer-Centric: Modeling Observer-Aware Relations for {3D} Scene Graph Generation},
  author        = {Sun, Jingjun and Wang, Chaowei and Liu, Zhirui and Tian, Jiaxu and
                   Yang, Ming and Wang, Yaoxing and Di, Yan and Gao, Shan},
  year          = {2026},
  eprint        = {2606.27412},
  archivePrefix = {arXiv},
  primaryClass  = {cs.CV},
  url           = {https://arxiv.org/abs/2606.27412}
}
```
