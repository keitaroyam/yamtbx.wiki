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
 Averaged P1 Cell= 5.17 10.25 20.74 90.00 90.00 90.00
 Possible symmetries:
   freq symmetry     a      b      c     alpha  beta   gamma reindex
      0 P 1          5.17  10.25  20.74  90.00  90.00  90.00 a,b,c
      0 P 1 2 1      5.17  10.25  20.74  90.00  90.00  90.00 a,b,c
      0 P 1 2 1     10.25   5.17  20.74  90.00  90.00  90.00 b,-a,c
      0 P 1 2 1      5.17  20.74  10.25  90.00  90.00  90.00 a,-c,b
     12 P 2 2 2      5.17  10.25  20.74  90.00  90.00  90.00 a,b,c

[ 2] 2 members:
 Averaged P1 Cell= 4.44 7.24 7.72 90.00 90.00 90.00
 Possible symmetries:
   freq symmetry     a      b      c     alpha  beta   gamma reindex
      0 P 1          4.44   7.24   7.72  90.00  90.00  90.00 a,b,c
      0 P 1 2 1      4.44   7.24   7.72  90.00  90.00  90.00 a,b,c
      0 P 1 2 1      4.44   7.72   7.24  90.00  90.00  90.00 a,-c,b
      0 P 1 2 1      7.24   4.44   7.72  90.00  90.00  90.00 b,-a,c
      0 C 1 2 1     10.58  10.58   4.44  90.00  90.00  93.63 b-c,b+c,a
      0 C 1 2 1     10.58  10.58   4.44  90.00  90.00  86.37 b+c,-b+c,a
      2 P 2 2 2      4.44   7.24   7.72  90.00  90.00  90.00 a,b,c
      0 C 2 2 2     10.58  10.58   4.44  90.00  90.00  86.37 b+c,-b+c,a
      0 P 4          7.24   7.72   4.44  90.00  90.00  90.00 b,c,a
      0 P 4 2 2      7.24   7.72   4.44  90.00  90.00  90.00 b,c,a


Input group number [1..2]: 1
Input symmetry number [0..4]: 4
```
Then go to merge_tst1/ directory and edit `merge_blend.sh`. Let us try `dmin=0.85` and `xscale.degrees_per_batch=1` (by default they are 2.8 and None, respectively).

When finished, open `blend_0.85A_framecc_b+B/report.html` with browser. The largest cluster (that is all data, but two datasets were rejected in merging) looked good.
```
 SPACE_GROUP_NUMBER=   16
 UNIT_CELL_CONSTANTS=     5.17    10.21    20.75  90.000  90.000  90.000

 SUBSET OF INTENSITY DATA WITH SIGNAL/NOISE >= -3.0 AS FUNCTION OF RESOLUTION
 RESOLUTION     NUMBER OF REFLECTIONS    COMPLETENESS R-FACTOR  R-FACTOR COMPARED I/SIGMA   R-meas  CC(1/2)  Anomal  SigAno   Nano
   LIMIT     OBSERVED  UNIQUE  POSSIBLE     OF DATA   observed  expected                                      Corr

     2.55         593      54        58       93.1%       5.5%      4.2%      593   56.85      5.8%    99.9*    44    1.661      14
     1.80        1448      88        89       98.9%      12.5%      8.5%     1448   38.37     12.9%    99.6*    -7    1.138      45
     1.47        1908     106       106      100.0%      19.0%     16.4%     1908   23.25     19.6%    99.4*   -16    0.933      61
     1.27        2219     122       122      100.0%      33.7%     35.4%     2219   10.97     34.7%    97.2*   -14    0.963      73
     1.14        2674     135       135      100.0%      43.1%     50.0%     2674    8.69     44.2%    96.1*   -15    0.733      92
     1.04        2608     131       131      100.0%      53.6%     77.0%     2608    5.81     55.0%    94.6*   -14    0.571      95
     0.96        3549     175       175      100.0%      91.7%    152.4%     3549    3.04     94.1%    90.0*   -16    0.484     117
     0.90        3340     166       166      100.0%     175.1%    321.8%     3340    1.53    179.7%    62.9*    11    0.511     125
     0.85        3166     158       158      100.0%     305.6%    594.7%     3166    0.96    313.5%    52.4*    -4    0.445     112
    total       21505    1135      1140       99.6%      46.9%     70.7%    21505   11.56     48.2%    99.1*    -8    0.673     734

Anisotropy:
direction B_eigen Resol(CC1/2=0.5)
       a*    4.11 0.70
       c*    0.75 0.91
       b*    2.10 0.97
```

Try structure determination and refinement. If you want to use shelx, `yamtbx/dataproc/xds/command_line/xds2shelx.py` can convert xscale.hkl to shelx format and prepare input files.