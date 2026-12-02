# Observer-Aware Relations (OAR)

**From Scene-Centric to Observer-Centric: Modeling Observer-Aware Relations for 3D Scene Graph Generation**  
**Accepted at AAAI 2027**

Jingjun Sun<sup>∗</sup>, Chaowei Wang<sup>∗</sup>, Zhirui Liu<sup>∗</sup>, Jiaxu Tian, Ming Yang, Yaoxing Wang, Yan Di, and Shan Gao<sup>†</sup>  
<sup>∗</sup> Equal contribution · <sup>†</sup> Corresponding author

[Project page and video demos](https://oar-predicate.github.io/) · [Paper (PDF)](https://arxiv.org/pdf/2606.27412) · [arXiv](https://arxiv.org/abs/2606.27412)

**Code release** — We will release the implementation in this repository.

## Overview

A chair is *left of* a desk and *standing on* the floor. Turn the observer frame by 180° and the chair is now *right of* the desk. It is still *standing on* the floor. OAR builds a 3D scene graph from a point cloud by modeling observer-dependent and observer-independent relations in separate graph networks. It combines their features to predict multiple relations for each object pair.

![A room shown in three observer frames. Directional labels change from right to front to left, while the support relation stays the same.](https://oar-predicate.github.io/assets/figures/overview.png)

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
