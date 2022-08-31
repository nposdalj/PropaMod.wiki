# Download ocean state data and generate sound speed profiles: `plotSSP.m`
`plotSSP.m` is responsible for calculating the sound speed profile at each study site.
The script calls the function `hycom_sampleMonths.m`, which samples ocean state data.
* hycom_sampleMonths.m is based on the script `ext_hycom_gofs_3_1.m`, which was created by Ganesh Gopalakrishnan to download HYCOM ocean state data as .mat files for a given region.

# 1. Required data
* Create a local folder on your device where HYCOM data can be downloaded

# 2. User input
Before hitting RUN, under Parameters defined by user, enter:
* The information for your input and export directories.
* Coordinates of your study sites.
* The months when your downloaded HYCOM data begins and ends.
* Select whether or not to plot SSPs as they are calculated. These plots are not saved.

# 3. Output
`plotSSP.m` will produce 3 tables for each site. These are the average SSP for the entire year, the average SSP for the month with the fastest average sound speed (calculated using the sound speeds every 100m between 200 and 1000m), and the average SSP for the month with the slowest average sound speed. The names of the minimum and maximum tables include the number of the month. Each table lists sound speeds from 0 m to 5000 m, with a resolution of 1 m.

plotSSP.m generates sound speeds down to a depth of 5000 m even if the bathymetry at the site is shallower. This allows the next process (bellhopDetRange.m) to model sound propagation at locations within a select radius of the site where the bathymetry is deeper.

# 4. Related scripts
* plotSSP.m calls the function `hycom_sampleMonths.m` to download HYCOM ocean state data.
  * In turn, hycom_sampleMonths.m calls `ext_hycom_gofs_93_0.m` to download the data.
* plotSSP.m calls the function `salt_water_c.m` to calculate sound speed using water temperature, salinity, and depth.
* plotSSP.m calls the function `inpaint_nans.m` to extrapolate theoretical sound speed below the bathymetry, using existing data points at that depth.