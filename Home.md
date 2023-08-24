![Banner and logo PropaMod.](https://github.com/nposdalj/PropaMod/blob/main/PM_GitHub_Banner.png)

Welcome to the PropaMod Wiki!

The PropaMod repository contains tools for modeling sound propagation for the purpose of marine mammal acoustic density estimation. 

PropaMod consists of two overarching steps, each associated with a central script. The user must enter their desired parameters in each.
1. Creating sound speed profiles with `makeSSP.m`
2. Modeling sound propagation with `bellhop_PropMod.m`, using the ray-tracing program BELLHOP[<sup>1</sup>](https://github.com/nposdalj/PropaMod/wiki/V.-References).

The workflow for PropaMod is summarized here:
![Workflow diagram for PropaMod.](https://github.com/nposdalj/PropaMod/blob/main/PropagationModeling_README_Figure2.png)

User-operated scripts (bold, color border) contain sections that the user must edit; other white scripts are functions called by the user-operated scripts. Yellow scripts are included in the Acoustics Toolbox. Red scripts are called only when using sediment data. Blue boxes are function outputs.

[PropaMod Repo Tutorial.pdf](https://github.com/nposdalj/PropaMod/files/12431559/PropaMod.Repo.Tutorial.pdf)

