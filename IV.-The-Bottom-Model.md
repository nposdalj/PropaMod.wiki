Accurately predicting the propagation of sound through the ocean requires an understanding of how propagating sound interacts with the sea floor. BELLHOP's ray-tracing algorithm is capable of accounting for the influence of the ocean bottom. We provide three methods for modeling the sea floor in the context of sound propagation:
* **Method A:** Model the sea floor as an acousto-elastic halfspace.
* **Method G:** Mackenzie, K. V. (1981). Nine-term equation for sound speed in the oceans. The Journal of the Acoustical Society of America, 70(3), 807-812. https://doi.org/10.1121/1.386920
Model the sea floor using grain size.
* **Method Y:** Model the sea floor using grain size; calculate shear speed by a separate method.

Methods G and Y additionally require the user to select a sediment dataset.

# 1. Bottom Model Methods
## Method A

Method A models the sea floor as an acousto-elastic halfspace. For this method, BELLHOP requires multiple inputs: the speed and attenuation, as well as the shear speed and shear attenuation, of propagating sound in the medium; and the density of the medium.

For Method A, the user must enter values for shear speed, density, and attenuation (as recommended defaults, we include 150 m/s, 1.7 g/cm<sup>3</sup>, and 0.1, respectively). This default density is chosen based on the average density of ocean sediments found by Tenzer and Gladkikh[<sup>5</sup>](https://github.com/nposdalj/PropaMod/wiki/V.-References). `bellhop_PropMod.m` automatically sets the sound speed in the sediment as equal to the SSP sound speed value at the sea floor at the site. `bellhop_PropMod.m` does not input shear attenuation to BELLHOP. The same parameters will be used for the acoustic properties of all radials.

## Method G

BELLHOP is capable of calculating the acoustic properties of the sea floor using grain size. When using Method G, `bellhop_PropMod.m` calls another function, `getGrainSize.m`. `getGrainSize.m` references ocean floor sediment data (the dataset is selected by the user) to assign a sediment grain size (on the phi scale) to each individual radial. `bellhop_PropMod.m` enters these grain sizes into BELLHOP, which automatically calculates an associated speed and attenuation, shear speed and shear attenuation, and density for the bottom. The values of the acoustic properties can vary by radial if `getGrainSize.m` assigns different grain sizes to different radials.

## Method Y

Like Method G, Method Y models the sea floor using grain size; however, Method Y assigns different values for the shear speed. For Method Y, the approximate depth of the sediment must be provided. After the grain size is determined for each radial, the function `hamilton_aehs.m` assigns the same speed and attenuation, shear attenuation, and density that BELLHOP would assign for each grain size.

`hamilton_aehs.m` assigns shear speeds using the methods of Hamilton[<sup>6</sup>](https://github.com/nposdalj/PropaMod/wiki/V.-References). For "Sand-type" sediments (phi grain sizes -1 to 4), shear speeds are assigned using **Equation 1**, where _c<sub>s</sub>_ is the shear speed and _d_ is the depth of the surficial sediment. For "clay-type" sediments (phi grain sizes 7 to 9), shear speeds are assigned using **Equation 2**.

**(1)**  _c<sub>s</sub> = 128d<sup>0.28</sup>_

**(2)** _c<sub>s</sub> = 116 + 4.65d_

# 4. Grain Size Data

For grain size-based bottom model methods (G or Y), the user must additionally select a sediment dataset.

## BST (B)

The Bottom Sediment Type (BST) database features a grid of sediment-type data, with near-global coverage and a general resolution of 5'. The database has higher resolution (6") data available in select regions. By default, `getGrainSize.m` uses this high-resolution data when possible; however, in the user-defined parameters, the user can select to only use the low-resolution data.

The BST data encodes sediment types according to multiple categorization systems, including the High Frequency Environmental Acoustics (HFEVA) model published by the Applied Physics Laboratory at the University of Washington[<sup>7</sup>](https://github.com/nposdalj/PropaMod/wiki/V.-References). The HFEVA model's 23 grain types are encoded in the BST as numbers 1-23; `getGrainSize.m` extracts these numeric codes and replaces them with the phi grain size associated with each sediment, as detailed by the APL-UW. The table below concisely lists the HFEVA sediment types alongside their grain sizes detailed by the APL-UW in Section IV, Table 2[<sup>7</sup>](https://github.com/nposdalj/PropaMod/wiki/V.-References) and the numeric codes used by the BST (see Table B-4 of the database's documentation).

<img src=https://github.com/nposdalj/PropaMod/blob/main/PropagationModeling_GrainSizeTable.png width="350" />


## IMLGS (I)

This dataset was acquired from the [Index to Marine and Lacustrine Geological Samples](https://www.ngdc.noaa.gov/mgg/curator/) and includes data from sediment samples obtained from coring. For select (most?) samples, the IMLGS data (an Excel spreadsheet) includes an assigned sediment type. Since these sediment names are not the same as those used by the HFEVA system, a rough system was developed to translate the IMLGS sediment types to the HFEVA classification. Other resources (the grain size classification developed by Wentworth[<sup>8</sup>](https://github.com/nposdalj/PropaMod/wiki/V.-References), as well as Colleen MacDonald's thesis) were used to assist in developing this translation. `getGrainSize.m` calls the function `imlgs2hfeva_WAT.m` to apply the translation.

# 5. Grain size selection

For grain size-based bottom model methods (G or Y), the program `getGrainSize.m` selects grain sizes for the radials using the following procedure, developed originally for this project.

Every sediment point (grid points from BST, or coring data from IMLGS) is assigned a weight according to its proximity to the site. The weight is calculated according to the equation _W = 1 - (0.75r / R)_, where _W_ is the weight value, _r_ is the distance of the sediment point from the site (in km), and _R_ is the chosen propagation modeling radius (in km).

Subsequently, the following is completed per radial:

For every point along the radial (the count and spacing of these points are determined by the range resolution entered in `bellhop_PropMod.m`), the distance away, grain size, and weight of the closest sediment data point to that point on the radial is logged. An adjusted weight value is calculated with the equation _W<sub>A</sub> = W - (0.75d / R)_, where _W<sub>A</sub>_ is the adjusted weight, _W_ is the sediment point's weight value, _d_ is the distance from the sediment point to this point on the radial (in km), and _R_ is the chosen propagation modeling radius (in km).

Finally, for the entire radial, all the unique grain sizes selected for its points are identified. For each unique grain size, the corresponding adjusted weights are totaled to get that grain size's "score" for the radial. The grain size with the largest score is selected and output as the grain size of the radial.