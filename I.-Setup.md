Using the PropaMod repository requires MATLAB 2021b or later.

* **Install the Acoustics Toolbox.** Head to http://oalib.hlsresearch.com/AcousticsToolbox/ and download the older of the two versions, which includes the source code.
![Screenshot of Acoustics Toolbox website.](https://github.com/nposdalj/PropaMod/blob/main/PropagationModeling_README_fig1.png)
* The toolbox includes BELLHOP, the program used to model sound propagation. For more information on BELLHOP, see the program’s [documentation](http://oalib.hlsresearch.com/Rays/HLS-2010-1.pdf).
* Download or clone the PropaMod repository.
* Add both the toolbox and PropaMod to your MATLAB path.
* Download the GEBCO netCDF file from this [shared Google Drive folder](https://drive.google.com/drive/u/0/folders/1GobUAoGQKX4JoeOPWG7vZL_-Oa_sg_Hf).
* On your device or on Google Drive, set up a directory for all of your data with the following subdirectories:
  * \HYCOM_oceanState
  * \SSPs
  * \Bathymetry
  * \Radials
  * \Plots
  * \DetSim_Workspace
  * \Sediment_Data†
    * \BST_Data\Sediments2.0_QAV_Analysis†
    * \IMLGS_Data\IMLGS_SPATIAL_QUERY_RESULTS†

† \Sediment_Data is only required when using grain size to model the interaction of propagating sound with the ocean bottom. Within \Sediment_Data, only one dataset (BST, or IMLGS) needs to be configured.