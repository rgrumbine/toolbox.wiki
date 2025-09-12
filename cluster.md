### Cluster analysis type tools by machine learning using sklearn

Three approaches are present -- kmeans clustering, gaussian mixtures, and decision trees. Programs are kmeans.py, gauss.py, and decision.py, respectively.  Also present are rekmeans.py, regauss.py, and redecision.py. The former set run from raw inputs. The latter set run on the output of the first, enabling re-testing or testing with different parameters to the clustering algorithms without the slow process of matching up to external data sets.

### Module reader 
does the bulk of the io work. 
'read' (the primary function) expects inputs:
* an ascii file of brightness temperatures with their latitude-longitude location
* a netcdf file 'posteriori.nc' which has flags per [Grumbine, 2009](https://polar.ncep.noaa.gov/mmab/tn282/)
* a grib file of sst for the day
* a grib file of ice concentrations for the day
as an sst filter is applied to the analysis, points which are warmer than 275.3 (the cutoff in [Grumbine, 1997 et seq.](https://polar.ncep.noaa.gov/mmab/tn120) are pre-emptively removed. The filter is being designed for the hard cases.

read then augments the brightness temperature vector with 'delta ratios' -- difference in temperature between two channels divided by their sum. This is applied to all pairs of channels i,j where i != j.

At the end, we have ary -- the 12 brightness temperatures along with flag, sst, ice concentration, latitude, longitude
and dr -- the 66 delta ratios augmented by the 12 brightness temperatures themselves.

'read2' is the same except that the delta ratio is (Ti^2 - Tj^2)/(Ti^2 + Tj^2)<br>
It turned out to not lead to very different, much less to better, answers.

'reread' reads in ary from the output of decision, gauss, or kmeans and fills out the dr array



