![Banner and logo PropagationModeling.](https://github.com/nposdalj/PropagationModeling/blob/main/PropagationModeling_Banner.png)

Welcome to the PropagationModeling wiki!

The PropagationModeling repository contains tools for modeling sound propagation for the purpose of marine animal density estimation.

PropagationModeling is centered on three main steps, each associated with a particular script. The user must enter their desired parameters in each.
1. Creating sound speed profiles with `makeSSP.m`
2. Modeling sound propagation with `bellhop_PropMod.m`
3. Preparing for detection simulation with `pDetSim_constructWS.m`

The workflow for PropagationModeling is summarized here:
![Workflow diagram for PropagationModeling.](https://github.com/nposdalj/PropagationModeling/blob/main/PropagationModeling_README_Fig2.png)

White scripts are included in PropagationModeling; yellow scripts are contained in the Acoustics Toolbox. Blue boxes are file outputs.
