## Raw data
* Available in [Zenodo](https://zenodo.org/record/5771491). [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.5771491.svg)](https://doi.org/10.5281/zenodo.5771491)
* Collected on [Titan Krios G4](https://structure.m.u-tokyo.ac.jp/emfacility/facility.html#Krios2) (300 kV)
* Ceta-D (indirect CMOS) detector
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

## Processing biotin data using DIALS+KAMO
### 1. Generate mask
It is recommended to make a beam stop mask. You can draw polygon on the dials.image_viewer window. Here is the parameters I used.
```sh
dials.import ../Camera_Ceta_1937_610_mm_Diffraction_Nano_20200821.emd
dials.generate_mask imported.expt use_trusted_range=false untrusted.polygon="2048 1023 1117 1021 1084 1013 1057 1001 1032 998 998 1002 978 1025 966 1059 970 1091 995 1118 1067 1118 1095 1107 1126 1082 1137 1081 2048 1085"
```

### 2. Indexing and integration
Please see [note for biotin collected using Talos](Processing-hemin-and-biotin-MicroED-data).
The difference is in `dials.import` command:
```
dials.import $root/$f geometry.detector.panel.origin=-29.43864,28.53116,-751.09 image_range=$vr mask=$mask goniometer.axes=1,0,0 slow_fast_beam_centre=1054,1031 wavelength=0.0196874889
```
Camera distance for `*_430_mm_*.emd`, `*_540_mm_*.emd`, and `*_610_mm_*.emd` are 751.09, 952.85, and 1075.09 mm, respectively.

valid rotation range data:
```
Camera_Ceta_0124_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.961033054242
Camera_Ceta_0024_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960977505492
Camera_Ceta_0027_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960977505492
Camera_Ceta_0112_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.961033054242
Camera_Ceta_0035_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960977505492
Camera_Ceta_0038_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960969569956
Camera_Ceta_0117_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960969569956
Camera_Ceta_0046_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960969569956
Camera_Ceta_0049_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.961001312099
Camera_Ceta_0120_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960977505492
Camera_Ceta_0059_430_mm_Diffraction_Nano_20200823.emd 1,62 -0.976501333262
Camera_Ceta_0102_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.961001312099
Camera_Ceta_0122_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960914021206
Camera_Ceta_0110_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.961001312099
Camera_Ceta_0148_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960945763349
Camera_Ceta_0004_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960945763349
Camera_Ceta_0127_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960969569956
Camera_Ceta_0007_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960937827813
Camera_Ceta_0130_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960993376563
Camera_Ceta_0010_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.961017183171
Camera_Ceta_0132_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960977505492
Camera_Ceta_0012_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960985441028
Camera_Ceta_0134_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.961033054242
Camera_Ceta_0015_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960898150135
Camera_Ceta_0137_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.961040989778
Camera_Ceta_0018_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.96096163442
Camera_Ceta_0021_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960977505492
Camera_Ceta_0139_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.961017183171
Camera_Ceta_0030_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.961017183171
Camera_Ceta_0032_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.961001312099
Camera_Ceta_0142_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.961025118706
Camera_Ceta_0041_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960993376563
Camera_Ceta_0043_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.96096163442
Camera_Ceta_0145_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960921956742
Camera_Ceta_0052_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.961017183171
Camera_Ceta_0056_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960993376563
Camera_Ceta_0001_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.961017183171
Camera_Ceta_0105_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.961025118706
Camera_Ceta_0108_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.961001312099
Camera_Ceta_0115_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.961001312099
Camera_Ceta_0150_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.961017183171
Camera_Ceta_0153_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960993376563
Camera_Ceta_0156_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960993376563
Camera_Ceta_0158_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.961001312099
Camera_Ceta_0201_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960969569956
Camera_Ceta_0203_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960993376563
Camera_Ceta_0206_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.961017183171
Camera_Ceta_0208_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960985441028
Camera_Ceta_0211_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960993376563
Camera_Ceta_0214_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960977505492
Camera_Ceta_0216_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960985441028
Camera_Ceta_0219_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.961001312099
Camera_Ceta_0221_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960993376563
Camera_Ceta_0224_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.961001312099
Camera_Ceta_0226_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.961088602992
Camera_Ceta_0228_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.961017183171
Camera_Ceta_0231_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960953698885
Camera_Ceta_0234_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960985441028
Camera_Ceta_0237_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.961040989778
Camera_Ceta_0239_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.961033054242
Camera_Ceta_0242_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.961040989778
Camera_Ceta_0245_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960985441028
Camera_Ceta_0247_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960977505492
Camera_Ceta_0249_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960985441028
Camera_Ceta_0252_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.961056860849
Camera_Ceta_0254_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.961120345135
Camera_Ceta_0257_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.961009247635
Camera_Ceta_0300_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.961033054242
Camera_Ceta_0303_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.961001312099
Camera_Ceta_0305_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960969569956
Camera_Ceta_0308_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960993376563
Camera_Ceta_0310_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.961033054242
Camera_Ceta_0313_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960969569956
Camera_Ceta_0315_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.961001312099
Camera_Ceta_0318_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.961048925313
Camera_Ceta_0320_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960977505492
Camera_Ceta_0323_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960969569956
Camera_Ceta_0325_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.96096163442
Camera_Ceta_0328_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.961017183171
Camera_Ceta_0331_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.961025118706
Camera_Ceta_0333_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.961033054242
Camera_Ceta_0335_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960969569956
Camera_Ceta_0338_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960985441028
Camera_Ceta_0340_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960953698885
Camera_Ceta_0342_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.961048925313
Camera_Ceta_0344_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.961033054242
Camera_Ceta_0347_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.961056860849
Camera_Ceta_0349_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.961001312099
Camera_Ceta_0351_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960985441028
Camera_Ceta_0354_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.961033054242
Camera_Ceta_0356_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.961040989778
Camera_Ceta_0359_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.961009247635
Camera_Ceta_0402_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.961064796385
Camera_Ceta_0404_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.961025118706
Camera_Ceta_0406_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960993376563
Camera_Ceta_0409_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.961009247635
Camera_Ceta_0411_430_mm_Diffraction_Nano_20200823.emd 2,63 -0.960753262611
Camera_Ceta_0413_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960969569956
Camera_Ceta_0416_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960953698885
Camera_Ceta_0418_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960937827813
Camera_Ceta_0421_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960937827813
Camera_Ceta_0424_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960969569956
Camera_Ceta_0426_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.961033054242
Camera_Ceta_0429_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960945763349
Camera_Ceta_0431_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.96096163442
Camera_Ceta_0433_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960937827813
Camera_Ceta_0435_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.961048925313
Camera_Ceta_0438_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960945763349
Camera_Ceta_0440_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.961025118706
Camera_Ceta_0443_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.961017183171
Camera_Ceta_0445_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.961001312099
Camera_Ceta_0448_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.961001312099
Camera_Ceta_0450_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960977505492
Camera_Ceta_0452_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960985441028
Camera_Ceta_0455_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960977505492
Camera_Ceta_0458_430_mm_Diffraction_Nano_20200823.emd 2,63 -0.960721008498
Camera_Ceta_0500_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960985441028
Camera_Ceta_0503_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.961040989778
Camera_Ceta_0506_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960945763349
Camera_Ceta_0508_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960993376563
Camera_Ceta_0511_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960945763349
Camera_Ceta_0514_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.961033054242
Camera_Ceta_0516_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960937827813
Camera_Ceta_0519_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960969569956
Camera_Ceta_0523_430_mm_Diffraction_Nano_20200823.emd 0,0 None
Camera_Ceta_0524_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.961048925313
Camera_Ceta_0526_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.961009247635
Camera_Ceta_0529_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.961025118706
Camera_Ceta_0532_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.961017183171
Camera_Ceta_0534_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.961017183171
Camera_Ceta_0537_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960969569956
Camera_Ceta_0539_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.961025118706
Camera_Ceta_0542_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960977505492
Camera_Ceta_0544_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960985441028
Camera_Ceta_0547_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.961001312099
Camera_Ceta_0549_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960977505492
Camera_Ceta_0551_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.961080667456
Camera_Ceta_0554_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960993376563
Camera_Ceta_0558_430_mm_Diffraction_Nano_20200823.emd 0,0 None
Camera_Ceta_0559_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.961001312099
Camera_Ceta_0602_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960882279063
Camera_Ceta_0604_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960937827813
Camera_Ceta_0606_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.961017183171
Camera_Ceta_0609_430_mm_Diffraction_Nano_20200823.emd 2,63 -0.960745199083
Camera_Ceta_0611_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960985441028
Camera_Ceta_0614_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960969569956
Camera_Ceta_0616_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.961009247635
Camera_Ceta_0618_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960953698885
Camera_Ceta_0621_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960985441028
Camera_Ceta_0623_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.961048925313
Camera_Ceta_0626_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960993376563
Camera_Ceta_0628_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960945763349
Camera_Ceta_0631_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960953698885
Camera_Ceta_0633_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.961001312099
Camera_Ceta_0636_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.961025118706
Camera_Ceta_0638_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960993376563
Camera_Ceta_0642_430_mm_Diffraction_Nano_20200823.emd 0,0 None
Camera_Ceta_0643_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.961033054242
Camera_Ceta_0646_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960985441028
Camera_Ceta_0648_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960985441028
Camera_Ceta_0651_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960985441028
Camera_Ceta_0653_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960953698885
Camera_Ceta_0656_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960953698885
Camera_Ceta_0658_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960985441028
Camera_Ceta_0700_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.961001312099
Camera_Ceta_0703_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960985441028
Camera_Ceta_0706_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960945763349
Camera_Ceta_0708_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.961001312099
Camera_Ceta_0710_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.961040989778
Camera_Ceta_0713_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.961009247635
Camera_Ceta_0716_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960993376563
Camera_Ceta_0719_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960937827813
Camera_Ceta_0722_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.961017183171
Camera_Ceta_0724_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960969569956
Camera_Ceta_0727_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960977505492
Camera_Ceta_0738_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.961009247635
Camera_Ceta_0741_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.961017183171
Camera_Ceta_0743_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960929892278
Camera_Ceta_0746_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.961001312099
Camera_Ceta_0748_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960945763349
Camera_Ceta_0751_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960969569956
Camera_Ceta_0753_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.961017183171
Camera_Ceta_0755_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960921956742
Camera_Ceta_0758_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.961040989778
Camera_Ceta_0800_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960985441028
Camera_Ceta_0803_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960945763349
Camera_Ceta_0805_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.961009247635
Camera_Ceta_0808_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.961009247635
Camera_Ceta_0810_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960977505492
Camera_Ceta_0813_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.961033054242
Camera_Ceta_0815_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960993376563
Camera_Ceta_0818_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960977505492
Camera_Ceta_0821_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960985441028
Camera_Ceta_0824_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960969569956
Camera_Ceta_0826_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.961001312099
Camera_Ceta_0829_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.961025118706
Camera_Ceta_0831_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960985441028
Camera_Ceta_0834_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960993376563
Camera_Ceta_0836_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.961001312099
Camera_Ceta_0838_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.961017183171
Camera_Ceta_0841_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960945763349
Camera_Ceta_0843_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960969569956
Camera_Ceta_0846_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960993376563
Camera_Ceta_0849_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960937827813
Camera_Ceta_0851_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.960977505492
Camera_Ceta_0854_430_mm_Diffraction_Nano_20200823.emd 2,63 -0.960745199083
Camera_Ceta_0856_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.961017183171
Camera_Ceta_0858_430_mm_Diffraction_Nano_20200823.emd 1,62 -0.976549714431
Camera_Ceta_0901_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.957890582094
Camera_Ceta_0904_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.961025118706
Camera_Ceta_0907_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.961017183171
Camera_Ceta_0909_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.961025118706
Camera_Ceta_0912_430_mm_Diffraction_Nano_20200823.emd 1,63 -0.961064796385
Camera_Ceta_0914_430_mm_Diffraction_Nano_20200823.emd 2,63 -0.960680690857
Camera_Ceta_2256_430_mm_Diffraction_Nano_20200822.emd 1,63 -0.961033054242
Camera_Ceta_2259_430_mm_Diffraction_Nano_20200822.emd 1,63 -0.960945763349
Camera_Ceta_2301_430_mm_Diffraction_Nano_20200822.emd 1,63 -0.960985441028
Camera_Ceta_2304_430_mm_Diffraction_Nano_20200822.emd 1,63 -0.961048925313
Camera_Ceta_2307_430_mm_Diffraction_Nano_20200822.emd 1,63 -0.960969569956
Camera_Ceta_2310_430_mm_Diffraction_Nano_20200822.emd 1,63 -0.960985441028
Camera_Ceta_2313_430_mm_Diffraction_Nano_20200822.emd 1,63 -0.961040989778
Camera_Ceta_2316_430_mm_Diffraction_Nano_20200822.emd 1,63 -0.961009247635
Camera_Ceta_2319_430_mm_Diffraction_Nano_20200822.emd 1,63 -0.960969569956
Camera_Ceta_2321_430_mm_Diffraction_Nano_20200822.emd 1,63 -0.961001312099
Camera_Ceta_2324_430_mm_Diffraction_Nano_20200822.emd 1,63 -0.960993376563
Camera_Ceta_2327_430_mm_Diffraction_Nano_20200822.emd 1,63 -0.961001312099
Camera_Ceta_2330_430_mm_Diffraction_Nano_20200822.emd 1,63 -0.960993376563
Camera_Ceta_2333_430_mm_Diffraction_Nano_20200822.emd 1,63 -0.960969569956
Camera_Ceta_2335_430_mm_Diffraction_Nano_20200822.emd 1,63 -0.961048925313
Camera_Ceta_2338_430_mm_Diffraction_Nano_20200822.emd 1,62 -0.960858088478
Camera_Ceta_2341_430_mm_Diffraction_Nano_20200822.emd 1,63 -0.961001312099
Camera_Ceta_2344_430_mm_Diffraction_Nano_20200822.emd 1,63 -0.960921956742
Camera_Ceta_2347_430_mm_Diffraction_Nano_20200822.emd 2,63 -0.960721008498
Camera_Ceta_2350_430_mm_Diffraction_Nano_20200822.emd 1,63 -0.961009247635
Camera_Ceta_2353_430_mm_Diffraction_Nano_20200822.emd 1,63 -0.961096538528
Camera_Ceta_2355_430_mm_Diffraction_Nano_20200822.emd 2,63 -0.960785516724
Camera_Ceta_2358_430_mm_Diffraction_Nano_20200822.emd 1,63 -0.960977505492
Camera_Ceta_2253_430_mm_Diffraction_Nano_20200822.emd 1,63 -0.961048925313
Camera_Ceta_0925_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961001312099
Camera_Ceta_0927_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960993376563
Camera_Ceta_0929_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960985441028
Camera_Ceta_0932_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961009247635
Camera_Ceta_0935_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961009247635
Camera_Ceta_0937_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.96096163442
Camera_Ceta_0939_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960969569956
Camera_Ceta_0942_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960921956742
Camera_Ceta_0945_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960977505492
Camera_Ceta_0947_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961040989778
Camera_Ceta_0950_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960977505492
Camera_Ceta_0953_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960977505492
Camera_Ceta_0955_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960953698885
Camera_Ceta_0957_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960969569956
Camera_Ceta_1000_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960993376563
Camera_Ceta_1002_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961033054242
Camera_Ceta_1005_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961033054242
Camera_Ceta_1007_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961048925313
Camera_Ceta_1010_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961033054242
Camera_Ceta_1013_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.96096163442
Camera_Ceta_1016_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960985441028
Camera_Ceta_1018_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961009247635
Camera_Ceta_1021_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961001312099
Camera_Ceta_1024_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960969569956
Camera_Ceta_1026_540_mm_Diffraction_Nano_20200823.emd 1,62 -0.960769389668
Camera_Ceta_1028_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.96096163442
Camera_Ceta_1031_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960945763349
Camera_Ceta_1033_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960969569956
Camera_Ceta_1035_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961064796385
Camera_Ceta_1038_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960969569956
Camera_Ceta_1040_540_mm_Diffraction_Nano_20200823.emd 2,63 -0.96076132614
Camera_Ceta_1042_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961001312099
Camera_Ceta_1045_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961040989778
Camera_Ceta_1047_540_mm_Diffraction_Nano_20200823.emd 2,63 -0.960785516724
Camera_Ceta_1050_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960977505492
Camera_Ceta_1052_540_mm_Diffraction_Nano_20200823.emd 1,62 -0.960737135555
Camera_Ceta_1055_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960977505492
Camera_Ceta_1057_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961048925313
Camera_Ceta_1059_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960977505492
Camera_Ceta_1102_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961009247635
Camera_Ceta_1104_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960985441028
Camera_Ceta_1106_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.96096163442
Camera_Ceta_1109_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961025118706
Camera_Ceta_1112_540_mm_Diffraction_Nano_20200823.emd 0,0 None
Camera_Ceta_1114_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961017183171
Camera_Ceta_1116_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.96096163442
Camera_Ceta_1119_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960977505492
Camera_Ceta_1121_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961104474064
Camera_Ceta_1123_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960969569956
Camera_Ceta_1126_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.96096163442
Camera_Ceta_1128_540_mm_Diffraction_Nano_20200823.emd 2,61 -0.960249023312
Camera_Ceta_1130_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961009247635
Camera_Ceta_1133_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961033054242
Camera_Ceta_1135_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961033054242
Camera_Ceta_1138_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961009247635
Camera_Ceta_1141_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960969569956
Camera_Ceta_1143_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960985441028
Camera_Ceta_1146_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960953698885
Camera_Ceta_1148_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960953698885
Camera_Ceta_1151_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961017183171
Camera_Ceta_1153_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960953698885
Camera_Ceta_1156_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961017183171
Camera_Ceta_1159_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961048925313
Camera_Ceta_1201_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961048925313
Camera_Ceta_1204_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961025118706
Camera_Ceta_1206_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961017183171
Camera_Ceta_1209_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.96096163442
Camera_Ceta_1212_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961040989778
Camera_Ceta_1214_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960993376563
Camera_Ceta_1217_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961017183171
Camera_Ceta_1219_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960898150135
Camera_Ceta_1222_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960977505492
Camera_Ceta_1224_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960985441028
Camera_Ceta_1227_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961096538528
Camera_Ceta_1229_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961056860849
Camera_Ceta_1232_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960993376563
Camera_Ceta_1234_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961080667456
Camera_Ceta_1238_540_mm_Diffraction_Nano_20200823.emd 0,0 None
Camera_Ceta_1239_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961001312099
Camera_Ceta_1242_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961056860849
Camera_Ceta_1244_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961001312099
Camera_Ceta_1247_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960993376563
Camera_Ceta_1249_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960985441028
Camera_Ceta_1252_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961009247635
Camera_Ceta_1254_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960969569956
Camera_Ceta_1257_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961009247635
Camera_Ceta_1259_540_mm_Diffraction_Nano_20200823.emd 2,63 -0.960729072027
Camera_Ceta_1302_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961096538528
Camera_Ceta_1304_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961025118706
Camera_Ceta_1307_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.96096163442
Camera_Ceta_1309_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960969569956
Camera_Ceta_1312_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961001312099
Camera_Ceta_1314_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960945763349
Camera_Ceta_1317_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960993376563
Camera_Ceta_1319_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961033054242
Camera_Ceta_1322_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961072731921
Camera_Ceta_1324_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960993376563
Camera_Ceta_1327_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960985441028
Camera_Ceta_1330_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961088602992
Camera_Ceta_1332_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.96096163442
Camera_Ceta_1335_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.96096163442
Camera_Ceta_1338_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961009247635
Camera_Ceta_1340_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960977505492
Camera_Ceta_1343_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960937827813
Camera_Ceta_1345_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960977505492
Camera_Ceta_1348_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960985441028
Camera_Ceta_1351_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961025118706
Camera_Ceta_1354_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961009247635
Camera_Ceta_1356_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960985441028
Camera_Ceta_1359_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960969569956
Camera_Ceta_1401_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961009247635
Camera_Ceta_1404_540_mm_Diffraction_Nano_20200823.emd 1,61 -0.960497080354
Camera_Ceta_1406_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960953698885
Camera_Ceta_1409_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961025118706
Camera_Ceta_1411_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961017183171
Camera_Ceta_1414_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961056860849
Camera_Ceta_1416_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961017183171
Camera_Ceta_1419_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961048925313
Camera_Ceta_1421_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.96096163442
Camera_Ceta_1424_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961040989778
Camera_Ceta_1426_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961001312099
Camera_Ceta_1428_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960985441028
Camera_Ceta_1431_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960985441028
Camera_Ceta_1433_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960985441028
Camera_Ceta_1436_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.96096163442
Camera_Ceta_1438_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960953698885
Camera_Ceta_1440_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961048925313
Camera_Ceta_1443_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960977505492
Camera_Ceta_1446_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960937827813
Camera_Ceta_1448_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961001312099
Camera_Ceta_1451_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.96096163442
Camera_Ceta_1453_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960977505492
Camera_Ceta_1456_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960993376563
Camera_Ceta_1458_540_mm_Diffraction_Nano_20200823.emd 2,63 -0.960745199083
Camera_Ceta_1501_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960929892278
Camera_Ceta_1504_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960914021206
Camera_Ceta_1506_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961001312099
Camera_Ceta_1509_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961009247635
Camera_Ceta_1512_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961040989778
Camera_Ceta_1514_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960985441028
Camera_Ceta_1516_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.96096163442
Camera_Ceta_1519_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960977505492
Camera_Ceta_1521_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960921956742
Camera_Ceta_1524_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961025118706
Camera_Ceta_1526_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961009247635
Camera_Ceta_1529_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960993376563
Camera_Ceta_1531_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960929892278
Camera_Ceta_1533_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961001312099
Camera_Ceta_1535_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961056860849
Camera_Ceta_1538_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960985441028
Camera_Ceta_1540_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960953698885
Camera_Ceta_1544_540_mm_Diffraction_Nano_20200823.emd 0,0 None
Camera_Ceta_1545_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960977505492
Camera_Ceta_1548_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960985441028
Camera_Ceta_1550_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961001312099
Camera_Ceta_1553_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961025118706
Camera_Ceta_1555_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961009247635
Camera_Ceta_1557_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.96096163442
Camera_Ceta_1600_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960977505492
Camera_Ceta_1602_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960977505492
Camera_Ceta_1605_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961064796385
Camera_Ceta_1607_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961025118706
Camera_Ceta_1610_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960977505492
Camera_Ceta_1612_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960977505492
Camera_Ceta_1615_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960929892278
Camera_Ceta_1617_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960993376563
Camera_Ceta_1620_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960985441028
Camera_Ceta_1623_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960993376563
Camera_Ceta_1625_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961009247635
Camera_Ceta_1627_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961017183171
Camera_Ceta_1630_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961056860849
Camera_Ceta_1641_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961025118706
Camera_Ceta_1644_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961017183171
Camera_Ceta_1646_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960985441028
Camera_Ceta_1649_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961009247635
Camera_Ceta_1651_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960953698885
Camera_Ceta_1654_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961072731921
Camera_Ceta_1657_540_mm_Diffraction_Nano_20200823.emd 1,60 -0.960249023312
Camera_Ceta_1700_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960993376563
Camera_Ceta_1702_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960993376563
Camera_Ceta_1704_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961056860849
Camera_Ceta_1707_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961033054242
Camera_Ceta_1710_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960937827813
Camera_Ceta_1712_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960929892278
Camera_Ceta_1714_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960993376563
Camera_Ceta_1717_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961009247635
Camera_Ceta_1719_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960945763349
Camera_Ceta_1722_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.957882646558
Camera_Ceta_1724_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961009247635
Camera_Ceta_1727_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961048925313
Camera_Ceta_1729_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.96090608567
Camera_Ceta_1755_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960937827813
Camera_Ceta_1758_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960977505492
Camera_Ceta_1801_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961033054242
Camera_Ceta_1803_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961025118706
Camera_Ceta_1806_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960977505492
Camera_Ceta_1809_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960985441028
Camera_Ceta_1812_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961001312099
Camera_Ceta_1815_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961025118706
Camera_Ceta_1817_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961025118706
Camera_Ceta_1820_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960929892278
Camera_Ceta_1822_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960977505492
Camera_Ceta_1825_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960993376563
Camera_Ceta_1827_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960985441028
Camera_Ceta_1829_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.96096163442
Camera_Ceta_1832_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961001312099
Camera_Ceta_1835_540_mm_Diffraction_Nano_20200823.emd 0,0 None
Camera_Ceta_1837_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961009247635
Camera_Ceta_1839_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960945763349
Camera_Ceta_1842_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961040989778
Camera_Ceta_1844_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961088602992
Camera_Ceta_1847_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961080667456
Camera_Ceta_1850_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960977505492
Camera_Ceta_1852_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961017183171
Camera_Ceta_1855_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960993376563
Camera_Ceta_1858_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961001312099
Camera_Ceta_1900_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960969569956
Camera_Ceta_1902_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960985441028
Camera_Ceta_1905_540_mm_Diffraction_Nano_20200823.emd 2,63 -0.960777453196
Camera_Ceta_1907_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961064796385
Camera_Ceta_1910_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960985441028
Camera_Ceta_1912_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961001312099
Camera_Ceta_1914_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960985441028
Camera_Ceta_1917_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960977505492
Camera_Ceta_1919_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960985441028
Camera_Ceta_1922_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961001312099
Camera_Ceta_1924_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961033054242
Camera_Ceta_1927_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961040989778
Camera_Ceta_1929_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961001312099
Camera_Ceta_1932_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961001312099
Camera_Ceta_1934_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.96096163442
Camera_Ceta_1936_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960993376563
Camera_Ceta_1939_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961001312099
Camera_Ceta_1942_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960969569956
Camera_Ceta_1944_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960969569956
Camera_Ceta_1947_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961001312099
Camera_Ceta_1949_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960929892278
Camera_Ceta_1951_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960985441028
Camera_Ceta_1954_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961017183171
Camera_Ceta_1956_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961009247635
Camera_Ceta_1959_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961040989778
Camera_Ceta_2001_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960969569956
Camera_Ceta_2003_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960977505492
Camera_Ceta_2006_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960993376563
Camera_Ceta_2008_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960945763349
Camera_Ceta_2011_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961040989778
Camera_Ceta_2013_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960929892278
Camera_Ceta_2016_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961025118706
Camera_Ceta_2020_540_mm_Diffraction_Nano_20200823.emd 0,0 None
Camera_Ceta_2021_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960937827813
Camera_Ceta_2023_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960953698885
Camera_Ceta_2026_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961072731921
Camera_Ceta_2028_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960993376563
Camera_Ceta_2030_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960953698885
Camera_Ceta_2033_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.961017183171
Camera_Ceta_2035_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960977505492
Camera_Ceta_2037_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960953698885
Camera_Ceta_2040_540_mm_Diffraction_Nano_20200823.emd 1,63 -0.960993376563
Camera_Ceta_2119_610_mm_Diffraction_Nano_20200821.emd 1,63 -0.960977505492
Camera_Ceta_1945_610_mm_Diffraction_Nano_20200821.emd 1,63 -0.960993376563
Camera_Ceta_2121_610_mm_Diffraction_Nano_20200821.emd 1,63 -0.960937827813
Camera_Ceta_1957_610_mm_Diffraction_Nano_20200821.emd 1,63 -0.960985441028
Camera_Ceta_2124_610_mm_Diffraction_Nano_20200821.emd 1,63 -0.961009247635
Camera_Ceta_2011_610_mm_Diffraction_Nano_20200821.emd 1,63 -0.961025118706
Camera_Ceta_2127_610_mm_Diffraction_Nano_20200821.emd 1,63 -0.960945763349
Camera_Ceta_2015_610_mm_Diffraction_Nano_20200821.emd 0,0 None
Camera_Ceta_2129_610_mm_Diffraction_Nano_20200821.emd 1,63 -0.960945763349
Camera_Ceta_2017_610_mm_Diffraction_Nano_20200821.emd 1,63 -0.961025118706
Camera_Ceta_2132_610_mm_Diffraction_Nano_20200821.emd 1,63 -0.961017183171
Camera_Ceta_2019_610_mm_Diffraction_Nano_20200821.emd 1,63 -0.961040989778
Camera_Ceta_2137_610_mm_Diffraction_Nano_20200821.emd 1,63 -0.960945763349
Camera_Ceta_2029_610_mm_Diffraction_Nano_20200821.emd 1,63 -0.961040989778
Camera_Ceta_2135_610_mm_Diffraction_Nano_20200821.emd 1,63 -0.960945763349
Camera_Ceta_2032_610_mm_Diffraction_Nano_20200821.emd 1,63 -0.961001312099
Camera_Ceta_2140_610_mm_Diffraction_Nano_20200821.emd 1,63 -0.960937827813
Camera_Ceta_2034_610_mm_Diffraction_Nano_20200821.emd 1,63 -0.960945763349
Camera_Ceta_2142_610_mm_Diffraction_Nano_20200821.emd 1,63 -0.961009247635
Camera_Ceta_2037_610_mm_Diffraction_Nano_20200821.emd 1,63 -0.960929892278
Camera_Ceta_2145_610_mm_Diffraction_Nano_20200821.emd 1,63 -0.960977505492
Camera_Ceta_2041_610_mm_Diffraction_Nano_20200821.emd 1,63 -0.960953698885
Camera_Ceta_2147_610_mm_Diffraction_Nano_20200821.emd 1,63 -0.96096163442
Camera_Ceta_2043_610_mm_Diffraction_Nano_20200821.emd 1,63 -0.960985441028
Camera_Ceta_2150_610_mm_Diffraction_Nano_20200821.emd 1,63 -0.960985441028
Camera_Ceta_2046_610_mm_Diffraction_Nano_20200821.emd 1,63 -0.961040989778
Camera_Ceta_2153_610_mm_Diffraction_Nano_20200821.emd 1,63 -0.961009247635
Camera_Ceta_2049_610_mm_Diffraction_Nano_20200821.emd 1,63 -0.961017183171
Camera_Ceta_2156_610_mm_Diffraction_Nano_20200821.emd 1,63 -0.960985441028
Camera_Ceta_2052_610_mm_Diffraction_Nano_20200821.emd 1,63 -0.960993376563
Camera_Ceta_2159_610_mm_Diffraction_Nano_20200821.emd 1,63 -0.960937827813
Camera_Ceta_2054_610_mm_Diffraction_Nano_20200821.emd 1,63 -0.961033054242
Camera_Ceta_2207_610_mm_Diffraction_Nano_20200821.emd 2,61 -0.960240691
Camera_Ceta_2057_610_mm_Diffraction_Nano_20200821.emd 1,63 -0.961025118706
Camera_Ceta_2209_610_mm_Diffraction_Nano_20200821.emd 1,63 -0.960985441028
Camera_Ceta_2100_610_mm_Diffraction_Nano_20200821.emd 1,63 -0.961040989778
Camera_Ceta_2212_610_mm_Diffraction_Nano_20200821.emd 1,63 -0.961017183171
Camera_Ceta_2103_610_mm_Diffraction_Nano_20200821.emd 1,63 -0.960953698885
Camera_Ceta_2215_610_mm_Diffraction_Nano_20200821.emd 1,63 -0.96096163442
Camera_Ceta_2105_610_mm_Diffraction_Nano_20200821.emd 1,63 -0.961009247635
Camera_Ceta_2217_610_mm_Diffraction_Nano_20200821.emd 1,63 -0.960977505492
Camera_Ceta_2108_610_mm_Diffraction_Nano_20200821.emd 1,63 -0.961033054242
Camera_Ceta_2220_610_mm_Diffraction_Nano_20200821.emd 1,63 -0.960969569956
Camera_Ceta_2111_610_mm_Diffraction_Nano_20200821.emd 1,63 -0.960993376563
Camera_Ceta_2223_610_mm_Diffraction_Nano_20200821.emd 1,63 -0.960993376563
Camera_Ceta_2113_610_mm_Diffraction_Nano_20200821.emd 1,63 -0.960993376563
Camera_Ceta_2226_610_mm_Diffraction_Nano_20200821.emd 1,63 -0.96096163442
Camera_Ceta_2116_610_mm_Diffraction_Nano_20200821.emd 1,63 -0.960977505492
Camera_Ceta_2201_610_mm_Diffraction_Nano_20200821.emd 1,63 -0.961040989778
Camera_Ceta_2228_610_mm_Diffraction_Nano_20200821.emd 1,63 -0.960945763349
Camera_Ceta_2204_610_mm_Diffraction_Nano_20200821.emd 1,63 -0.961017183171
Camera_Ceta_1937_610_mm_Diffraction_Nano_20200821.emd 1,30 0.0
Camera_Ceta_2231_610_mm_Diffraction_Nano_20200821.emd 1,63 -0.960993376563
Camera_Ceta_2235_610_mm_Diffraction_Nano_20200821.emd 0,0 None
Camera_Ceta_2237_610_mm_Diffraction_Nano_20200821.emd 1,63 -0.960945763349
Camera_Ceta_2239_610_mm_Diffraction_Nano_20200821.emd 1,63 -0.960985441028
Camera_Ceta_2242_610_mm_Diffraction_Nano_20200821.emd 1,63 -0.961017183171
Camera_Ceta_2245_610_mm_Diffraction_Nano_20200821.emd 1,63 -0.960985441028
Camera_Ceta_2248_610_mm_Diffraction_Nano_20200821.emd 1,63 -0.961033054242
Camera_Ceta_2251_610_mm_Diffraction_Nano_20200821.emd 1,63 -0.961001312099
Camera_Ceta_2253_610_mm_Diffraction_Nano_20200821.emd 1,63 -0.960993376563
Camera_Ceta_2256_610_mm_Diffraction_Nano_20200821.emd 1,63 -0.961001312099
Camera_Ceta_2258_610_mm_Diffraction_Nano_20200821.emd 1,63 -0.960993376563
Camera_Ceta_2301_610_mm_Diffraction_Nano_20200821.emd 1,63 -0.961001312099
Camera_Ceta_2304_610_mm_Diffraction_Nano_20200821.emd 1,63 -0.961048925313
Camera_Ceta_2306_610_mm_Diffraction_Nano_20200821.emd 1,63 -0.960945763349
```

### 3. Merging
430_mm (235/235 datasets indexed, outlier rejection by KAMO, scaled by XSCALE) 197 merged
```
 UNIT_CELL_CONSTANTS= 5.134 10.201 20.760 90.000 90.000 90.000

 SUBSET OF INTENSITY DATA WITH SIGNAL/NOISE >= -3.0 AS FUNCTION OF RESOLUTION
 RESOLUTION     NUMBER OF REFLECTIONS    COMPLETENESS R-FACTOR  R-FACTOR COMPARED I/SIGMA   R-meas  CC(1/2)  Anomal  SigAno   Nano
   LIMIT     OBSERVED  UNIQUE  POSSIBLE     OF DATA   observed  expected                                      Corr

     1.80       38813     142       146       97.3%       7.2%      5.3%    38813  221.09      7.2%   100.0*    88*   4.677      58
     1.27       76038     225       225      100.0%      14.5%     10.4%    76038  140.98     14.5%   100.0*    59*   3.174     134
     1.04       99381     267       267      100.0%      23.1%     20.3%    99381   88.99     23.2%    99.9*    58*   2.583     184
     0.90      133079     338       338      100.0%      38.9%     49.6%   133079   42.04     39.0%    99.8*    50*   1.731     240
     0.80      147866     374       374      100.0%      71.5%    121.8%   147866   18.39     71.6%    99.4*    26*   0.790     280
     0.73      149670     390       390      100.0%     125.6%    246.2%   149670   10.15    125.8%    98.4*    22*   0.596     303
     0.68      165585     400       400      100.0%     252.4%    522.6%   165585    5.71    252.7%    96.3*    21*   0.482     314
     0.64      150816     390       390      100.0%     595.8%   1261.0%   150816    3.37    596.6%    93.7*     5    0.410     310
     0.60      218493     526       526      100.0%    9035.2%  19434.5%   218493    1.86   9046.3%    91.6*     2    0.375     425
    total     1179741    3052      3056       99.9%      98.1%    188.1%  1179741   38.17     98.2%    99.9*    40*   1.080    2248
```

540 mm (246/253 datasets indexed, outlier rejection by KAMO, scaled by XSCALE) 209 merged
```
 UNIT_CELL_CONSTANTS= 5.124 10.178 20.750 90.000 90.000 90.000

 SUBSET OF INTENSITY DATA WITH SIGNAL/NOISE >= -3.0 AS FUNCTION OF RESOLUTION
 RESOLUTION     NUMBER OF REFLECTIONS    COMPLETENESS R-FACTOR  R-FACTOR COMPARED I/SIGMA   R-meas  CC(1/2)  Anomal  SigAno   Nano
   LIMIT     OBSERVED  UNIQUE  POSSIBLE     OF DATA   observed  expected                                      Corr

     1.80       41526     143       144       99.3%       7.4%      5.3%    41526  230.78      7.4%   100.0*    85*   4.365      56
     1.27       80735     223       223      100.0%      15.3%     11.3%    80735  140.23     15.3%   100.0*    50*   3.344     134
     1.04      109023     270       270      100.0%      24.0%     22.6%   109023   85.62     24.0%    99.9*    56*   2.595     186
     0.90      140867     333       333      100.0%      40.2%     55.1%   140867   39.07     40.3%    99.7*    55*   1.674     235
     0.80      158640     377       377      100.0%      76.8%    138.3%   158640   16.48     76.9%    99.2*    36*   0.821     282
     0.73      157562     382       382      100.0%     143.2%    295.0%   157562    8.49    143.4%    98.2*    26*   0.594     295
     0.68      178896     401       401      100.0%     325.1%    700.3%   178896    4.43    325.5%    94.8*     6    0.454     318
     0.64      134089     387       387      100.0%    1050.3%   2291.3%   134089    2.04   1051.9%    85.1*     0    0.375     306
     0.60      132634     524       524      100.0%     -99.9%    -99.9%   132634    0.00    -99.9%    22.9*     1    0.319     424
    total     1133972    3040      3041      100.0%      84.0%    160.0%  1133972   37.10     84.1%    99.7*    40*   1.060    2236
```