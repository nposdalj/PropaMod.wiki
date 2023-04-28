![Banner and logo PropaMod.](https://github.com/nposdalj/PropaMod/blob/main/PM_GitHub_Banner.png)

Welcome to the PropaMod wiki!

The PropaMod repository contains tools for modeling sound propagation for the purpose of marine animal density estimation.

PropaMod is centered on three main steps, each associated with a particular script. The user must enter their desired parameters in each.
1. Creating sound speed profiles with `makeSSP.m`
2. Modeling sound propagation with `bellhop_PropMod.m`
3. Preparing for detection simulation with `pDetSim_constructWS.m`

The workflow for PropaMod is summarized here:
![Workflow diagram for PropaMod.](https://github.com/nposdalj/PropaMod/blob/main/PropagationModeling_README_Fig2_revised.png)

White scripts are included in PropaMod; yellow scripts are contained in the Acoustics Toolbox. Blue boxes are file outputs.
