# Observer-Aware Relations (OAR)

**From Scene-Centric to Observer-Centric: Modeling Observer-Aware Relations for 3D Scene Graph Generation**  
**Accepted at AAAI 2027**

Jingjun Sun<sup>∗</sup>, Chaowei Wang<sup>∗</sup>, Zhirui Liu<sup>∗</sup>, Jiaxu Tian, Ming Yang, Yaoxing Wang, Yan Di, and Shan Gao<sup>†</sup>  
<sup>∗</sup> Equal contribution · <sup>†</sup> Corresponding author

[![Project page and video demos](https://img.shields.io/badge/Project_Page_%26_Demos-315C82?style=for-the-badge&logo=github&logoColor=white)](https://oar-predicate.github.io/) [![Paper (PDF)](https://img.shields.io/badge/Paper-PDF-356454?style=for-the-badge&logo=readthedocs&logoColor=white)](https://arxiv.org/pdf/2606.27412) [![arXiv 2606.27412](https://img.shields.io/badge/arXiv-2606.27412-B31B1B?style=for-the-badge&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2606.27412)

**Code release** — We will release the implementation in this repository.

## Overview

A chair is *left of* a desk and *standing on* the floor. Turn the observer frame by 180° and the chair is now *right of* the desk. It is still *standing on* the floor. OAR builds a 3D scene graph from a point cloud by modeling observer-dependent and observer-independent relations in separate graph networks. It combines their features to predict multiple relations for each object pair.

![A 90° observer-frame turn maps left to front. A 180° turn swaps left with right and front with behind.](./observer-reorientation.png)

On the 3DSSG predicate classification benchmark, OAR achieves **86.0% R@50 at 0°** and **84.5% at 90°** without frame-reorientation augmentation during training. [Full results (Table 3)](https://arxiv.org/pdf/2606.27412#page=7)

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
