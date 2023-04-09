Using the PropaMod repository requires MATLAB 2016b or later. [Note to fact check this actually works in later versions]

* **Install the Acoustics Toolbox.** Head to http://oalib.hlsresearch.com/AcousticsToolbox/ and download the older of the two versions, which includes the source code.
![Screenshot of Acoustics Toolbox website.](https://github.com/nposdalj/PropaMod/blob/main/PropagationModeling_README_fig1.png)
* The toolbox includes BELLHOP, the program used to model sound propagation. For more information on BELLHOP, see the program’s [documentation](http://oalib.hlsresearch.com/Rays/HLS-2010-1.pdf).
* Download or clone the PropaMod repository.
* **Add the toolbox and PropaMod to your MATLAB path.**
* Download the GEBCO netCDF file from this [shared Google Drive folder](https://drive.google.com/drive/u/0/folders/1GobUAoGQKX4JoeOPWG7vZL_-Oa_sg_Hf).
* On your device or on Google Drive, set up a directory for all of your data with the following subdirectories:
  * \HYCOM_oceanState
  * \SSPs
  * \Bathymetry
  * \Radials
  * \Plots
  * \DetSim_Workspace
  * \Sediment_Data     <- ONLY required if using bottom model Options G or Y in bellhop_PropMod.m