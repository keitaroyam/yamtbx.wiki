The following describes how OX2R datasets can be processed using KAMO (documentation in [Japanese](https://github.com/keitaroyam/yamtbx/blob/master/doc/kamo-ja.md) / [English](https://github.com/keitaroyam/yamtbx/blob/master/doc/kamo-en.md)).

## References
* Original paper

## Raw data
* Will be available soon
* MX225HS CCD detector (2x2 binning), 1 Å wavelength
* Manually collected data
  * 466 datasets (but one lost) from 36 pins
  * 10×8 μm<sup>2</sup> beam
  * 1, 2, 3, 4, or 6°/dataset (mostly 3°), mostly 1°/frame (2°/frame when 2°/dataset), shuttered collection
* Automatically collected data (ZOO)
  * 339 datasets from 26 pins
  * Mostly 10×8 μm<sup>2</sup> beam (one 5×5, twenty 15×8 μm<sup>2</sup> datasets)
  * 5 or 6°/dataset, 1°/frame, shuttered collection (without 4 shutterless datasets)
* <i>C</i>2; a=, b=, c= Å

## How data were processed in the original paper
As this was the first sample for small-wedge data collection at BL32XU, various data collections parameters were tested.
In original paper, they are all processed and merged (outliers were rejected).
