The following describes how triose-phosphate/phosphate translocator (TPT) datasets can be processed using KAMO (documentation in [Japanese](https://github.com/keitaroyam/yamtbx/blob/master/doc/kamo-ja.md) / [English](https://github.com/keitaroyam/yamtbx/blob/master/doc/kamo-en.md)).

## References
* Original paper
  * Lee *et al.* (2017) "Structure of the triose-phosphate/phosphate translocator reveals the basis of substrate specificity." *Nature Plants* doi: [10.1038/s41477-017-0022-8](https://doi.org/10.1038/s41477-017-0022-8)
* Structures described here
  * P<sub>i</sub>-bound [PDB: 5Y78](http://www.rcsb.org/pdb/explore/explore.do?structureId=5Y78)
  * 3-PGA-bound [PDB: 5Y79](http://www.rcsb.org/pdb/explore/explore.do?structureId=5Y79)

## Raw data
* Will be available somewhere soon
* Collected on BL32XU, SPring-8 using 1 Å wavelength and 10-20×2-10 μm<sup>2</sup> beam
* <i>P</i>2<sub>1</sub>2<sub>1</sub>2, a\~107, b\~165, c\~41 Å
* P<sub>i</sub>-bound (5Y78)
  * 98 small-wedge (10°/dataset) datasets with MX225-HS CCD detector
  * One 30° dataset with MX225-HS CCD detector
  * 624 small-wedge (3-10°/dataset) datasets with EIGER X 9M detector
* 3-PGA-bound (5Y79)
  * 332 small-wedge (3-10°/dataset) datasets with EIGER X 9M detector
* 1°/frame (CCD) or 0.1°/frame (EIGER), shutterless


## How data were processed in the original paper

### Processing of individual datasets
GUI command 'kamo' was used by following parameters: `unit_cell="41 106 165 90 90 90" space_group="p222" auto_frame_exclude_spot_based=true` for 5Y78 and `unit_cell="106 165 41 90 90 90" space_group="P21212"` for 5Y79. XDS versions used were May 1, 2016  BUILT=20160617 (5Y78) and Oct 15, 2015 (5Y79). 598 (5Y78) and 250 (5Y79) datasets were processed and prepared for merging.

### Merging
Hierarchical clustering was performed using CC at 2.5 Å (5Y78) or BLEND (5Y79) and second-largest clusters were used. Outlier rejection was performed based on frame-CC, and `em.b+bfactor` (5Y78) or `em.b` (5Y79). For 5Y78, kamo.multi\_merge was executed at 1.9 Å resolution and the selected result was re-scaled at 2.1 Å manually.