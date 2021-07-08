## Raw data
* Available in [Zenodo](https://zenodo.org/record/3366892). [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.3366892.svg)](https://doi.org/10.5281/zenodo.3366892)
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

**Attention:** There was a bug in oscillation width calculation in FormatEMD.py, which was fixed in Feb 20, 2020. Please update if using old one.

See also [here](https://dials.github.io/documentation/tutorials/dials_for_ed.html) for the tips for electron diffraction data processing.

## Processing biotin data using DIALS+KAMO
### 1. Generate mask
It is recommended to make a beam stop mask. You can draw polygon on the dials.image_viewer window. Here is the parameters I used. Unfortunately biotin data include several binning modes, so I created a mask using 1x1 binning mode and divided the numbers by 2 or 4 for others.
```sh
dials.import ../Camera_Nano_Ceta_2044_850_mm.emd output.experiments=imported_1x1.expt
dials.generate_mask imported_1x1.expt use_trusted_range=false output.mask=1x1.mask untrusted.polygon="0 1925 1889 1925 1983 1883 2089 1867 2249 1883 2345 1945 2611 2015 2611 2037 2425 2089 2347 2107 2293 2141 2265 2165 2091 2195 2003 2181 1913 2139 1881 2129 0 2129 0 1925"

dials.import ../Camera_Nano_Ceta_2143_850_mm.emd output.experiments=imported_2x2.expt
dials.generate_mask imported_2x2.expt use_trusted_range=false output.mask=2x2.mask untrusted.polygon="0 962 944 962 991 941 1044 933 1124 941 1172 972 1305 1007 1305 1018 1212 1044 1173 1053 1146 1070 1132 1082 1045 1097 1001 1090 956 1069 940 1064 0 1064 0 962"

dials.import ../Camera_Nano_Ceta_2130_850_mm.emd output.experiments=imported_4x4.expt
dials.generate_mask imported_4x4.expt use_trusted_range=false output.mask=4x4.mask untrusted.polygon="0 481 472 481 495 470 522 466 562 470 586 486 652 503 652 509 606 522 586 526 573 535 566 541 522 548 500 545 478 534 470 532 0 532 0 481"
```

### 2. Indexing and integration
Here is the script to process all datasets (assuming you have \*.emd files in the same directory):
```sh
for n in 2044 2122 2130 2143 2149 2154 2200 2215 2218 2229 2237 2249 2256 2308 2315 2317
do
 f=Camera_Nano_Ceta_${n}_850_mm.emd
 vr=`awk '/'$f'/{print $2}' ../valid_ranges.txt`
 bin=`awk '/'$f'/{print $2}' ../image_sizes.txt`
 echo $f, $vr, $bin

 mkdir dials_$n
 cat <<+ > dials_$n/run.sh
cd $PWD/dials_$n
dials.import ../Camera_Nano_Ceta_${n}_850_mm.emd geometry.detector.panel.origin=-29.43864,28.53116,-793.52 goniometer.axes=0,1,0 image_range=$vr mask=../mask/${bin}x${bin}.mask
DXTBX_EMD_OFFSET=200 dials.find_spots nproc=\$NSLOTS threshold.dispersion.global_threshold=200  d_max=8 imported.expt
dials.search_beam_position imported.expt strong.refl nproc=\$NSLOTS
test -e optimised.expt && db=optimised.expt || db=imported.expt
dials.index strong.refl \$db detector.fix=distance space_group=p222 || exit
dials.refine indexed.expt indexed.refl scan_varying=true detector.fix=distance
test -e refined.expt && prefix=refined || prefix=indexed
DXTBX_EMD_OFFSET=200 dials.integrate \${prefix}.expt \${prefix}.refl prediction.d_min=0.8 nproc=\$NSLOTS || exit
mkdir exported
cd exported
dials.export ../integrated.expt ../integrated.refl  format=xds_ascii
+
 qsub -S /bin/bash -V -wd $PWD/dials_$n -j y -pe smp 4 dials_$n/run.sh
# If you want to run locally (do not have qsub), remove a line above and uncomment the next line:
# env NSLOTS=4 sh dials_$n/run.sh
done
```
If you don't use `qsub`, read the comment lines (starting with #) above.

Here is valid\_ranges.txt where images with a constant rotation speed (this is told when importing data):
```
Camera_Nano_Ceta_2044_850_mm.emd 2,43
Camera_Nano_Ceta_2122_850_mm.emd 1,89
Camera_Nano_Ceta_2130_850_mm.emd 1,41
Camera_Nano_Ceta_2143_850_mm.emd 1,42
Camera_Nano_Ceta_2149_850_mm.emd 2,42
Camera_Nano_Ceta_2154_850_mm.emd 1,42
Camera_Nano_Ceta_2200_850_mm.emd 1,42
Camera_Nano_Ceta_2215_850_mm.emd 2,42
Camera_Nano_Ceta_2218_850_mm.emd 3,42
Camera_Nano_Ceta_2229_850_mm.emd 1,42
Camera_Nano_Ceta_2237_850_mm.emd 2,43
Camera_Nano_Ceta_2249_850_mm.emd 1,42
Camera_Nano_Ceta_2256_850_mm.emd 2,42
Camera_Nano_Ceta_2308_850_mm.emd 1,42
Camera_Nano_Ceta_2315_850_mm.emd 1,42
Camera_Nano_Ceta_2317_850_mm.emd 1,11
```

Here is image\_sizes.txt:
```
file bin dim0 dim1 dim2
Camera_Nano_Ceta_2044_850_mm.emd 1 4096 4096 44
Camera_Nano_Ceta_2122_850_mm.emd 4 1024 1024 89
Camera_Nano_Ceta_2130_850_mm.emd 4 1024 1024 41
Camera_Nano_Ceta_2143_850_mm.emd 2 2048 2048 43
Camera_Nano_Ceta_2149_850_mm.emd 2 2048 2048 43
Camera_Nano_Ceta_2154_850_mm.emd 2 2048 2048 43
Camera_Nano_Ceta_2200_850_mm.emd 2 2048 2048 43
Camera_Nano_Ceta_2215_850_mm.emd 2 2048 2048 43
Camera_Nano_Ceta_2218_850_mm.emd 2 2048 2048 43
Camera_Nano_Ceta_2229_850_mm.emd 2 2048 2048 42
Camera_Nano_Ceta_2237_850_mm.emd 2 2048 2048 43
Camera_Nano_Ceta_2249_850_mm.emd 2 2048 2048 43
Camera_Nano_Ceta_2256_850_mm.emd 2 2048 2048 43
Camera_Nano_Ceta_2308_850_mm.emd 2 2048 2048 43
Camera_Nano_Ceta_2315_850_mm.emd 2 2048 2048 45
Camera_Nano_Ceta_2317_850_mm.emd 2 2048 2048 11
```

Notes
* In this case `goniometer.axes=0,1,0` but this may be different even for the same type of microscope. If you have MicroED package it can be `1,0,0` but it should be checked.
* I specified `space_group=p222` in `dials.index` because I already confirmed. When you process data for the first time, `dials.index` should be run without `space_group=` option and then run `dials.refine_bravais_settings indexed.expt indexed.refl detector.fix=distance`.

### 3. Merging
After running the script, I think you have 14 DIALS.HKL in `dials_*/exported/`. Let us prepare files for merging.
```sh
kamo.multi_prep_merging workdir=merge_tst1 xdsdir=\*/exported/
```
It should say:
```
Making groups from 14 results

[ 1] 12 members:
 Averaged P1 Cell= 5.17 10.26 20.73 90.00 90.00 90.00
 Possible symmetries:
   freq symmetry     a      b      c     alpha  beta   gamma reindex
      0 P 1          5.17  10.26  20.73  90.00  90.00  90.00 a,b,c
      0 P 1 2 1      5.17  10.26  20.73  90.00  90.00  90.00 a,b,c
      0 P 1 2 1     10.26   5.17  20.73  90.00  90.00  90.00 b,-a,c
      0 P 1 2 1      5.17  20.73  10.26  90.00  90.00  90.00 a,-c,b
     12 P 2 2 2      5.17  10.26  20.73  90.00  90.00  90.00 a,b,c

[ 2] 1 members:
 Averaged P1 Cell= 4.44 7.23 23.16 90.00 90.00 90.00
 Possible symmetries:
   freq symmetry     a      b      c     alpha  beta   gamma reindex
      0 P 1          4.44   7.23  23.16  90.00  90.00  90.00 a,b,c
      0 P 1 2 1      4.44   7.23  23.16  90.00  90.00  90.00 a,b,c
      0 P 1 2 1      7.23   4.44  23.16  90.00  90.00  90.00 b,-a,c
      0 P 1 2 1      4.44  23.16   7.23  90.00  90.00  90.00 a,-c,b
      1 P 2 2 2      4.44   7.23  23.16  90.00  90.00  90.00 a,b,c

[ 3] 1 members:
 Averaged P1 Cell= 4.41 7.26 7.69 90.00 90.00 90.00
 Possible symmetries:
   freq symmetry     a      b      c     alpha  beta   gamma reindex
      0 P 1          4.41   7.26   7.69  90.00  90.00  90.00 a,b,c
      0 P 1 2 1      4.41   7.26   7.69  90.00  90.00  90.00 a,b,c
      0 P 1 2 1      4.41   7.69   7.26  90.00  90.00  90.00 a,-c,b
      0 P 1 2 1      7.26   4.41   7.69  90.00  90.00  90.00 b,-a,c
      0 C 1 2 1     10.58  10.58   4.41  90.00  90.00  93.27 b-c,b+c,a
      0 C 1 2 1     10.58  10.58   4.41  90.00  90.00  86.73 b+c,-b+c,a
      1 P 2 2 2      4.41   7.26   7.69  90.00  90.00  90.00 a,b,c
      0 C 2 2 2     10.58  10.58   4.41  90.00  90.00  86.73 b+c,-b+c,a
      0 P 4          7.26   7.69   4.41  90.00  90.00  90.00 b,c,a
      0 P 4 2 2      7.26   7.69   4.41  90.00  90.00  90.00 b,c,a

Input group number [1..3]: 1
Input symmetry number [0..4]: 4
```
Then go to merge_tst1/ directory and edit `merge_blend.sh`. Let us try `dmin=0.85` and `xscale.degrees_per_batch=1` (by default they are 2.8 and None, respectively).

When finished, open `blend_0.85A_framecc_b+B/report.html` with browser. The largest cluster (that is all data, but two datasets were rejected in merging) looked good.
```
 SPACE_GROUP_NUMBER=   16
 UNIT_CELL_CONSTANTS=     5.17    10.26    20.74  90.000  90.000  90.000

 SUBSET OF INTENSITY DATA WITH SIGNAL/NOISE >= -3.0 AS FUNCTION OF RESOLUTION
 RESOLUTION     NUMBER OF REFLECTIONS    COMPLETENESS R-FACTOR  R-FACTOR COMPARED I/SIGMA   R-meas  CC(1/2)  Anomal  SigAno   Nano
   LIMIT     OBSERVED  UNIQUE  POSSIBLE     OF DATA   observed  expected                                      Corr

     2.55         619      54        58       93.1%       6.0%      4.5%      619   53.69      6.3%    99.9*    43    1.963      14
     1.80        1522      89        89      100.0%      12.7%      9.0%     1522   35.69     13.1%    99.7*   -15    1.166      45
     1.47        2006     106       106      100.0%      20.1%     17.2%     2006   22.34     20.7%    99.5*     4    1.051      61
     1.27        2396     126       126      100.0%      35.7%     38.5%     2396   10.32     36.7%    97.8*    -3    0.781      76
     1.14        2745     133       133      100.0%      44.5%     54.0%     2745    8.33     45.7%    94.7*   -24    0.725      90
     1.04        2769     135       135      100.0%      57.2%     84.4%     2769    5.56     58.6%    95.2*   -25    0.567      96
     0.96        3658     172       172      100.0%     103.4%    177.3%     3658    2.78    106.0%    89.2*   -18    0.459     118
     0.90        3450     166       166      100.0%     193.7%    361.5%     3450    1.38    198.5%    61.4*    -4    0.482     123
     0.85        3378     163       163      100.0%     403.1%    755.6%     3378    0.85    413.2%    50.8*    -8    0.431     116
    total       22543    1144      1148       99.7%      51.1%     78.0%    22543   10.88     52.4%    99.1*    -9    0.658     739

Anisotropy:
direction B_eigen Resol(CC1/2=0.5)
       a*    4.14 0.39
       c*    0.71 0.97
       b*    2.32 1.01
```

Try structure determination and refinement. If you want to use shelx, `yamtbx/dataproc/xds/command_line/xds2shelx.py` can convert xscale.hkl to shelx format and prepare input files. For example,
```sh
yamtbx.python -myamtbx.dataproc.xds.command_line.xds2shelx xscale.hkl
```
Then you will find shelx/xscale.ins.