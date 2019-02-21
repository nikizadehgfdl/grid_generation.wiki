
Runoff file

```
git clone https://github.com/adcroft/regrid_runoff.git

cd WHERE_MOSAIC_GRID_IS

wget  -nv http://data1.gfdl.noaa.gov/~nnz/mom4/COREv2/data_IAF/CORRECTED/calendar_years/runoff.daitren.iaf.20120419.nc

wget -nv http://data1.gfdl.noaa.gov/~nnz/mom4/COREv2/data_IAF/CORRECTED/calendar_years/runoff.daitren.clim.10FEB2011.nc -O runoff.daitren.clim.v2011.02.10.nc


../adcroft/regrid_runoff/regrid_runoff.py --fast_pickle ocean_hgrid.nc ocean_mask.nc runoff.daitren.clim.v2011.02.10.nc --fms runoff.daitren.clim.2880x2240.v20180716.nc

../adcroft/regrid_runoff/regrid_runoff.py  --fast_pickle ocean_hgrid.nc ocean_mask.nc runoff.daitren.iaf.20120419.nc --fms -n 720 runoff.daitren.iaf.2880x2240.v20180716.nc

```

seawifs

```
git clone --depth=50 --branch=master https://github.com/adcroft/OM4_025_seawifs.git adcroft/OM4_025_seawifs
cd adcroft/OM4_025_seawifs
git checkout -qf 5bb8973f0bc5ad3d24793a4cf2a58cf6966ffe3e
git submodule update --init --recursive

cd WHERE_MOSAIC_GRID_IS
wget -nv ftp://ftp.gfdl.noaa.gov/perm/Alistair.Adcroft/datasets/seawifs-clim-1997-2010.nc.gz
gunzip seawifs-clim-1997-2010.nc.gz

#or
#ln -s ../rawSourceDataNeedsInterpolation/seawifs-clim-1997-2010.nc .

../adcroft/OM4_025_seawifs/interp_and_fill/interp_and_fill.py ocean_hgrid.nc ocean_mask.nc seawifs-clim-1997-2010.nc  chlor_a --fms seawifs-clim-1997-2010.2880x2240.v20180716.nc

```

salt restore
```
git clone --depth=50 --branch=master https://github.com/adcroft/OM4_025_salt_restore.git adcroft/OM4_025_salt_restore
cd adcroft/OM4_025_salt_restore
git submodule update --init --recursive

wget -nv http://data1.gfdl.noaa.gov/~nnz/mom4/COREv1/support_data/PHC2_salx.2004_08_03.nc
md5sum -c PHC2_salx.2004_08_03.nc.md5
module load nco/4.3.1
ncap2 -h -O -s 'time(:)={15,45,76,106,136,168,198,228,258,288,320,350}' PHC2_salx.2004_08_03.nc PHC2_salx.2004_08_03.corrected.nc
ncatted -h -O -a units,time,o,c,'days since 1900-01-01 00:00:00' PHC2_salx.2004_08_03.corrected.nc
ncatted -h -O -a long_name,time,o,c,'Day of year' PHC2_salx.2004_08_03.corrected.nc
ncatted -h -O -a calendar,time,c,c,'julian' PHC2_salx.2004_08_03.corrected.nc
ncatted -h -O -a modulo,time,c,c,' ' PHC2_salx.2004_08_03.corrected.nc
ncatted -h -O -a calendar_type,time,c,c,'julian' PHC2_salx.2004_08_03.corrected.nc
md5sum -c PHC2_salx.2004_08_03.corrected.nc.md5

cd WHERE_MOSAIC_GRID_IS
ln -s ../adcroft/OM4_025_salt_restore/PHC2_salx.2004_08_03.corrected.nc .
../adcroft/OM4_025_seawifs/interp_and_fill/interp_and_fill.py ocean_hgrid.nc ocean_mask.nc PHC2_salx.2004_08_03.corrected.nc SALT --fms --closest salt_restore_PHC2.2880x2240.v20180716.nc

```

geothermal heat

```
git clone --depth=50 --branch=master https://github.com/adcroft/OM4_025_preprocessing_geothermal.git adcroft/OM4_025_preprocessing_geothermal
cd adcroft/OM4_025_preprocessing_geothermal
git checkout -qf 2b3ce3d4b9b841587db83165ec87f446c58a4164
git clone https://github.com/adcroft/convert_Davies_2013.git
cd convert_Davies_2013
wget -O ggge20271-sup-0003-Data_Table1_Eq_lon_lat_Global_HF.csv "https://agupubs.onlinelibrary.wiley.com/action/downloadSupplement?doi=10.1002%2Fggge.20271&file=ggge20271-sup-0003-Data_Table1_Eq_lon_lat_Global_HF.csv"
/net2/nnz/opt/anaconda3/envs/py3/bin/python convert_Davies_2013.py  
cd WHERE_MOSAIC_GRID_IS
ln -s /net2/nnz/adcroft/OM4_025_preprocessing_geothermal/convert_Davies_2013 .
/net2/nnz/opt/anaconda3/envs/py3/bin/python /net2/nnz/adcroft/OM4_025_preprocessing_geothermal/regrid_geothermal.py

```
