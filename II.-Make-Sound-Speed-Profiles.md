`makeSSP.m` is responsible for calculating the sound speed profile at each study site.
The script calls the function `hycom_sampleMonths.m`, which samples ocean state data.
* hycom_sampleMonths.m is based on the script `ext_hycom_gofs_3_1.m`, which was created by Dr. Ganesh Gopalakrishnan to download HYCOM ocean state data as .mat files for a given region. `ext_hycom_gofs_93_0.m`, a function called by `hycom_sampleMonths.m`, was also created by Dr. Gopalakrishnan for the same purpose.

# 1. Required data
* Create a local folder on your device where HYCOM data can be downloaded.

# 2. User input
`makeSSP.m` calculates sound speed profiles for all the sites in your region simultaneously.

Before hitting RUN, under Parameters defined by user, enter:
* The information for your input and export directories, as well as your local HYCOM download directory. (This local directory has been implemented in case your final directory is on Google Drive via File Steam, as the scripts cannot save there directly.)
* The coordinates of your study sites.
* The start and end months of your study period.
* Select whether or not to plot SSPs as they are calculated. These plots are not saved.



# 3. Output
`makeSSP.m` will produce 3 tables for each site. These are the average SSP for the entire year, the average SSP for the month with the fastest average sound speed (calculated using the sound speeds every 100m between 200 and 1000m), and the average SSP for the month with the slowest average sound speed. The names of the minimum and maximum tables include the number of the month. Each table lists sound speeds from 0 m to 5000 m, with a resolution of 1 m.

plotSSP.m generates sound speeds down to a depth of 5000 m even if the bathymetry at the site is shallower. This allows the next process (bellhop_PropMod.m) to model sound propagation at locations within a select radius of the site where the bathymetry is deeper.

## Understanding and using the maximum and minimum outputs
Sound speed in the ocean can vary with seasonal changes in water temperature and salinity. By identifying and producing SSPs for the maximum and minimum months, makeSSP.m allows you to perform sensitivity analysis and gauge how much your propagation models and your detection simulations vary between two seasonal extremes.

To find the months with maximum and minimum sound speeds, [put what makeSSP.m does here]

The next script, bellhop_PropMod.m, will provide options to run propagation modeling for the average sound speed, the maximum month, or the minimum month.

# 4. Related scripts
* makeSSP.m calls the function `hycom_sampleMonths.m` to download HYCOM ocean state data.
  * In turn, hycom_sampleMonths.m calls `ext_hycom_gofs_93_0.m` to download the data.
* makeSSP.m calls the function `salt_water_c.m` to calculate sound speed using water temperature, salinity, and depth.
* makeSSP.m calls the function `inpaint_nans.m` to extrapolate theoretical sound speed below the bathymetry, using existing data points at that depth.