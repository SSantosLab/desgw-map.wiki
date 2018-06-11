# **Welcome to the desgw-map wiki!**

## DECam Tiling for HSC
We need to replace the tiling pattern for DECam, now that HSC is done.

Adopt the mathematics that DECals and BLISS adopted:
http://www.mpe.mpg.de/~4most/4FS/geodesic_pattern_list.html

with code at:
http://www.antiprism.com/index.html

specifically using the code at: 
http://www.antiprism.com/programs/geodesic.html


#### For DECam:
```unix
geodesic_tiling_pattern_npts17282.txt
```
which was created using:
```unix
src/geodesic -c 2 -f 29 ico | src/off2crds | awk 'function acos2(a,h){return(atan2(((h)**2-(a)**2)**0.5,(a)))} BEGIN {pi=4.*atan2(1.,1.);} //{i++;x=$1;y=$2;z=$3;phi=atan2(y,x);theta=acos2(z,1.);ra=(phi*180./pi)+180.;dec=90.-(theta*180./pi);print ra,dec}' > geodesic_tiling_pattern_npts17282.txt
```

#### For HSC
```unix 
geodesic_tiling_pattern_npts27002.txt
```
which was created using:
```unix
src/geodesic -c 2 -f 29 ico | src/off2crds | awk 'function acos2(a,h){return(atan2(((h)**2-(a)**2)**0.5,(a)))} BEGIN {pi=4.*atan2(1.,1.);} //{i++;x=$1;y=$2;z=$3;phi=atan2(y,x);theta=acos2(z,1.);ra=(phi*180./pi)+180.;dec=90.-(theta*180./pi);print ra,dec}' > geodesic_tiling_pattern_npts27002.txt
```