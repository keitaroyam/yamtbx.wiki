The following describes how _A. thaliana_ DTX14 (AtDTX14) datasets can be processed using KAMO (documentation in [Japanese](https://github.com/keitaroyam/yamtbx/blob/master/doc/kamo-ja.md) / [English](https://github.com/keitaroyam/yamtbx/blob/master/doc/kamo-en.md)).

## References
* Original paper
  * Miyauchi *et al.* (2017) "Structural basis for xenobiotic extrusion by eukaryotic MATE transporter." *Nature Communications* doi: [10.1038/s41467-017-01541-0](https://doi.org/10.1038/s41467-017-01541-0) PDB: [5Y50](http://www.rcsb.org/pdb/explore/explore.do?structureId=5Y50)

## Raw data
* Will be available soon
* MX225HS CCD detector (2x2 binning), 10×10 or 18×10 μm<sup>2</sup> beam, 1 Å wavelength
* 5, 10, or 20°/dataset, 1°/frame (shutterless)
* 288 and 85 datasets collected automatically (ZOO system) and manually from 10+22 cryoloops
* <i>P</i>2<sub>1</sub>2<sub>1</sub>2<sub>1</sub>; a=52.8, b=86.8, c=116.4 Å

## How data were processed in the original paper

GUI command 'kamo' was used by specifying `exclude_resolution_range=4.55,4.4` to exclude a strong ring pattern by lipid. XDS (ver. May 1, 2016  BUILT=20160617) was used for integration and no prior crystal information was employed.
