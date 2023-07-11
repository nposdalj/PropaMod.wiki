`makeSSP.m` is responsible for calculating the sound speed profile (SSP) at each study site.
The script calls the function `hycom_sampleMonths.m`, which samples ocean state data.
* hycom_sampleMonths.m is based on the script `ext_hycom_gofs_3_1.m`, which was created by Dr. Ganesh Gopalakrishnan to download HYCOM ocean state data as .mat files for a given region. `ext_hycom_gofs_93_0.m`, a function called by `hycom_sampleMonths.m`, was also created by Dr. Gopalakrishnan for the same purpose.

# 1. Required data
* Create a local folder on your device where HYCOM data can be downloaded.

# 2. User input
`makeSSP.m` calculates sound speed profiles for all the sites in your region simultaneously.

Before hitting RUN, under Parameters defined by user, enter:
* The information for your input and export directories, as well as your local HYCOM download directory. (This local directory has been implemented in case your final directory is on Google Drive via File Steam, as the scripts cannot save there directly.)
* The coordinates of your study region (your study sites should be well within this)
* The start and end months of your study period.
* Select whether or not to plot SSPs as they are calculated. These plots are not saved.



# 3. Output
`makeSSP.m` will produce 3 tables for each site. These are the average SSP for the entire year, the average SSP for the month with the fastest average sound speed (calculated using the sound speeds every 100m between 200 and 1000m), and the average SSP for the month with the slowest average sound speed. The names of the minimum and maximum table files include the number of the month. Each table lists sound speeds from 0 m to 5000 m, with a resolution of 1 m.

plotSSP.m generates sound speeds down to a depth of 5000 m even if the bathymetry at the site is shallower. This allows the next process (bellhop_PropMod.m) to model sound propagation at locations within a select radius of the site where the bathymetry is deeper.

## Understanding and using the maximum and minimum outputs
Sound speed in the ocean can vary with seasonal changes in water temperature and salinity. By identifying and producing SSPs for the maximum and minimum months, `makeSSP.m` allows you to perform sensitivity analysis and gauge how much your propagation models and your detection simulations vary between two seasonal extremes. The algorithm by which `makeSSP.m` finds the months with maximum and minimum sound speeds is detailed at the end of the next section.

The next script, `bellhop_PropMod.m`, will provide options to run propagation modeling for the average sound speed, the maximum month, or the minimum month.

# 4. How `makeSSP.m` works
## Download environmental data
`makeSSP.m` calls `hycom_sampleMonths.m` to sample HYCOM data for the north Western Atlantic (WAT) region for each month in the time period specified. For each month, `hycom_sampleMonths.m` attempts to obtain noon and midnight data from the first day in the month which has both. This is done to space monthly samples as evenly as possible, while accounting for time gaps in HYCOM’s data. The first day of the month is attempted, then the second and the third. If the third day lacks noon and/or midnight data, the month is excluded from the data. For each successful month, `hycom_sampleMonths.m` outputs two .mat files (midnight and noon data) named with the format **YYYYMMDD**T**HHMMSS**.

## Make SSPs
For each month, the corresponding midnight and noon HYCOM samples are loaded, and their values for temperature and salinity are averaged. From the average environmental data, a 3-dimensional matrix of sound speeds is calculated for the region using `salt_water_c.m`[<sup>2</sup>](https://github.com/nposdalj/PropaMod/wiki/V.-References). This matrix includes 40 depth levels. The function `inpaint_nans.m`[<sup>3</sup>](https://github.com/nposdalj/PropaMod/wiki/V.-References) is called on each depth level (independently of the others) to fill in any missing sound speed values via extrapolation from the nearest points that do have data***.

The code interpolates the sound speed values at each depth level to the coordinates of the study sites, generating site-specific sound speed profiles (SSPs) for the given month.

After all the monthly SSPs have been generated for the requested time period, the average SSP for each month in the year is calculated for each site (e.g., June is averaged from 06/2016, 06/2017, 06/2018, etc.)

**Average site SSPs:** For each site, all twelve monthly SSPs are averaged to get the total-average SSP. Because the 40 depth levels represented by the average SSP are unevenly spaced, the sound speeds are interpolated across depth to produce a complete SSP from 0-5000m depth, with 1-m resolution. The final site SSPs are plotted on-screen and saved to the chosen directory as an `.xlsx` file.

**Min-speed and max-speed site SSPs:** For each site, the average sound speed across 9 depths of the average SSP (depths 200m through 1000m, every 100m) is calculated for each Month. Then, for each site, the months with the lowest and highest averages are identified. The complete SSPs for these two months are fetched and interpolated, similarly to the total average SSP. They are saved as `SSPMmin_XX.xlsx` and `SSPMmax_XX.xlsx`, where `XX` is the “slowest” or “fastest” month, respectively.


# 5. Related scripts
* `makeSSP.m` calls the function `hycom_sampleMonths.m` to download HYCOM ocean state data.
  * In turn, hycom_sampleMonths.m calls `ext_hycom_gofs_93_0.m` to download the data.
* `makeSSP.m` calls the function `salt_water_c.m`[<sup>2</sup>](https://github.com/nposdalj/PropaMod/wiki/V.-References) to calculate sound speed using water temperature, salinity, and depth.
* `makeSSP.m` calls the function `inpaint_nans.m`[<sup>3</sup>](https://github.com/nposdalj/PropaMod/wiki/V.-References) to extrapolate theoretical sound speed below the bathymetry, using existing data points at that depth.

# 6. Sensitivity Analysis
As sound speed in the ocean varies seasonally, the sensitivity of the propagation models to seasonal shifts in sound speed was analyzed, using site NC as a test subject. For each month of the year, the average sound speed was calculated among nine depth levels (200m through 1000 m, spaced 10m apart). Partial sound propagation models (each with 4 evenly spaced radials around the hydrophone) were generated for the months with the greatest and least average sound speeds (September and August, respectively) at NC. A visual comparison of the radial cross sections of received level revealed no significant difference between the two models, so it was concluded that the overall average sound speed profile could be used to model sound propagation reliably.