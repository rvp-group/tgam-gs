<div align="center">

# Triangulation-Guided and Adaptive Matching for 3DGS Surface Reconstruction

[Lorenzo De Rebotti](https://lderebotti.github.io)<sup>1</sup>,
[Emanuele Giacomini](https://emanuelegiacomini.github.io/)<sup>1</sup>,
[Luca Di Giammarino](https://digiamm.github.io/)<sup>1</sup>,
[Martin R. Oswald](https://oswaldm.github.io/)<sup>2</sup>,
[Giorgio Grisetti](https://sites.google.com/dis.uniroma1.it/grisetti/home)<sup>1</sup>

<sup>1</sup>Sapienza University of Rome, Italy &emsp; <sup>2</sup>University of St. Gallen, Switzerland

[![arXiv](https://img.shields.io/badge/arXiv-2612.08286-b31b1b.svg)](https://arxiv.org/abs/2612.08286)
[![Project page](https://img.shields.io/badge/Project-page-E07B39.svg)](https://rvp-group.github.io/tgam-gs/)

<img src="docs/assets/img/teaser.jpg" alt="Ignatius: 3DGS rendering and extracted mesh, with zooms colored by distance to the ground-truth scan for GGGS, Gaussian Wrapping, and ours" width="100%">

</div>

A multi-view loss for 3D Gaussian Splatting surface reconstruction that pairs each view with **neighbors at a wide triangulation angle** and compares patches with a **bilateral window** that does not cross intensity edges.
With one set of parameters for every dataset and no monocular priors, it reconstructs the most accurate surfaces among the compared methods on DTU, Tanks and Temples, and ScanNet++.

## Code

Coming soon. Watch the repository to be notified of the release.

## Citation

```bibtex
@article{derebotti2026tgam,
  title   = {Triangulation-Guided and Adaptive Matching for 3DGS Surface Reconstruction},
  author  = {De Rebotti, Lorenzo and Giacomini, Emanuele and Di Giammarino, Luca and Oswald, Martin R. and Grisetti, Giorgio},
  journal = {arXiv preprint arXiv:2612.08286},
  year    = {2026}
}
```

## Acknowledgments

This work was partially supported by the Italian Space Agency (ASI) under the framework of the PEGASUS Agreement/Contract No. 2025-5-I.0.
