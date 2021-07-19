## Raw data
* Available in [Zenodo](https://zenodo.org/record/5042710). [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.5042710.svg)](https://doi.org/10.5281/zenodo.5042710)
* Collected on [Talos Arctica G2](https://structure.m.u-tokyo.ac.jp/emfacility/facility.html#Talos) (200 kV)
* Ceta (indirect CMOS) detector
* Images collected using Velox software (.emd format)
* Stage tilt controlled using SerialEM

## Preparation
Here I use DIALS-2.1.0. Please download and install [DIALS](https://dials.github.io/installation.html) first.

To process emd files using DIALS, you need to install the dxtbx class. Please download [FormatEMD.py](https://raw.githubusercontent.com/keitaroyam/yamtbx/master/dxtbx_formats/FormatEMD.py) and execute
```sh
dxtbx.install_format -g FormatEMD.py
```
Specify `-u` instead of `-g` if you do not have permission to DIALS installation directory.

See also [here](https://dials.github.io/documentation/tutorials/dials_for_ed.html) for the tips for electron diffraction data processing.

## Processing phenoxypyridone data using DIALS+KAMO
### 1. Generate a mask
See [rac-COT<sup>E</sup>](Processing-rac-COTE-MicroED-data)
### 2. Prepare metadata
See [rac-COT<sup>E</sup>](Processing-rac-COTE-MicroED-data)
