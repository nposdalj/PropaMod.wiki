# Configuration of the bottom model
BELLHOP is capable of accounting for the interaction of propagating sound with the sediment on the sea floor. We provide two methods for modeling the sea floor in the context of sound propagation:

# 1. Option "A": Model the sea floor as an acousto-elastic halfspace.

When modeling the sea floor as an acousto-elastic halfspace, BELLHOP requires multiple inputs: the speed and attenuation, as well as the shear speed and shear attenuation, of propagating sound in the medium; and the density of the medium.

For Option A in `bellhop_PropMod.m`, the user must enter values for shear speed, density, and attenuation (as recommended defaults, we include 150 m/s, 1.7 g/cm<sup>3</sup>, and 0.1, respectively). This default denisty is chosen based on the average density of ocean sediments found by Tenzer and Gladkikh[<sup>1</sup>](https://github.com/nposdalj/PropaMod/wiki/III.-Propagation-Modeling#references). `bellhop_PropMod.m` automatically sets the sound speed in the sediment as equal to the SSP sound speed value at the sea floor at the site. `bellhop_PropMod.m` does not input shear attenuation to BELLHOP.

When using Option A, the same set of values is used for the acoustic properties all radials.

## 2. Option "G": Model the sea floor using grain size.

BELLHOP is also capable of calculating the acoustic properties of the sea floor using grain size. When using Option G, `bellhop_PropMod.m` calls another function, `getGrainSize.m`. `getGrainSize.m` references ocean floor sediment data (the dataset is selected by the user) to assign a sediment grain size (on the phi scale) to each individual radial. `bellhop_PropMod.m` enters these grain sizes into BELLHOP, which automatically calculates an associated speed and attenuation, shear speed and shear attenuation, and density for the bottom.

Unlike with Option A, under Option G, the values of acoustic properties can vary by radial if `getGrainSize.m` doesn't assign the same grain size to every radial.

## 3. Option "Y": Model the sea floor using grain size, but calculate shear speed separately.

Option Y is nearly identical to Option G, but assigns different values for the shear speed. For Option Y, the approximate depth of the sediment must be provided. After the grain size is determined for each radial, the function `hamilton_aehs.m` assigns the same speed and attenuation, shear attenuation, and density which BELLHOP would assign for each grain size.

`hamilton_aehs.m` assigns shear speeds using the methods of Hamilton[<sup>3</sup>](https://github.com/nposdalj/PropaMod/wiki/III.-Propagation-Modeling#references). For "Sand-type" sediments (phi grain sizes -1 to 4), shear speeds are assigned using **Equation 1**, where _c<sub>s</sub>_ is the shear speed and _d_ is the depth of the surficial sediment. For "clay-type" sediments (phi grain sizes 7 to 9), shear speeds are assigned using **Equation 2**.

**(1)**  _c<sub>s</sub> = 128d<sup>0.28</sup>_

**(2)** _c<sub>s</sub> = 116 + 4.65d_

## 4. Grain Size Data for Options G and Y

For grain size-based bottom model options (G or Y), the user must additionally select a sediment dataset.

**BST (B).** The Bottom Sediment Type (BST) database is a global (real or simulated?) grid of sediment type data, with a general resolution of 5'. The database has higher resolution (6") data available in select regions, and by default, `getGrainSize.m` uses this high-resolution dataset when possible. In the user-defined parameters, the user may select to only use low-resolution data and ignore high-resolution data, if desired.

Among other classifications (? best/accurate wording?), the BST data encodes sediment types according to the High Frequency Environmental Acoustics (HFEVA) classification, which includes 23 grain sizes numbered 1-23. `getGrainSize.m` extracts these numeric codes and replaces them with the phi grain size associated with each sediment, as detailed by the APL-UW in Section IV, Table 2 (is this the original/best reference?).

**Sediment Option I: IMLGS.** This dataset was acquired from the [Index to Marine and Lacustrine Geological Samples](https://www.ngdc.noaa.gov/mgg/curator/) and includes data from sediment samples obtained from coring. For select (most?) samples, the IMLGS data (an Excel spreadsheet) includes an assigned sediment type. Since these sediment names are not the same as those used by the HFEVA system, a rough system was developed to translate the IMLGS sediment types to the HFEVA classification. Other resources (the grain size classification developed by Wentworth[<sup>4</sup>](https://github.com/nposdalj/PropaMod/wiki/III.-Propagation-Modeling#references), as well as Colleen MacDonald's thesis) were used to assist in developing this translation. `getGrainSize.m` calls the function `imlgs2hfeva_WAT.m` to apply the translation.
