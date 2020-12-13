Welcome to Anna's fork of the observational_large_ensemble wiki!

I wasn't able to cdo remap Raw OLENS output, because of an issue with cdo interpreting the lat and lon metadata 

Fix: 

`for i in {0001..0050}; do`
`ncatted -O -a units,lon,a,c,degrees_east tas_member${i}_192101-201412.nc`
`ncatted -O -a units,lat,a,c,degrees_north tas_member${i}_192101-201412.nc`
`ncatted -O -a axis,lon,a,c,X tas_member${i}_192101-201412.nc`
`ncatted -O -a axis,lat,a,c,Y tas_member${i}_192101-201412.nc`
`done`

Then 2D conservative remapping: 

`for i in {0001..0050}; do`
`cdo -O -b F64 -remapcon2,[target_grid].nc tas_member${i}_192101-201412.nc tas_member${i}_192101-201412_g025.nc`
`done`




