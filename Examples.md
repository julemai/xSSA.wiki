We provide some examples for the Extended Sobol' Sensitivity Analysis method that is not only able to estimate parametric sensitivities but also the sensitivity of process options and processes. We use the examples used in our publication:
1. [Benchmark model](#benchmark-model) (Setup A in Figure 1)
2. [Salmon River catchment using RAVEN hydrologic modelling framework](#salmon-river-catchment-using-raven-hydrologic-modeling-framework) (Setup B in Figure 1)
3. [MOPEX 12 using RAVEN hydrologic modelling framework](#mopex-12-using-raven-hydrologic-modeling-framework) (Setup B in Figure 1)

<figure>
    <p align="center">
    <img src="https://github.com/julemai/xSSA/wiki/images/figures/figure_1.png" width="90%" height="90%" />
    </p>
    <font size="1">
    <figcaption width="50%"> <b>Figure 1</b>: The two model setups used in this study. (A) The first serves as an artificial benchmark model since sensitivities of parameters, process options and processes can be derived analytically. The benchmark example consists of three processes: <i>A</i>, <i>B</i>, and <i>C</i>. The three processes are connected through <i>A * B + C</i> to obtain the hypothetical model outputs. Processes <i>A</i> and <i>C</i> have two options, process <i>B</i> has three. The parameters <i>x<sub>i</sub></i> required for each process option are listed right of the respective process options. The parameters <i>x<sub>1</sub></i> and <i>x<sub>3</sub></i> appear in multiple process options and processes. The process formulations can be found in Eq.s 2-8 in our publication. (B) The second setup is used for a sensitivity analysis of the hydrologic modeling framework Raven. The three options <i>M<sub>i</sub></i> are used for the infiltration process, three options <i>N<sub>i</sub></i> for quickflow, two options <i>O<sub>i</sub></i> for evaporation, two options <i>P<sub>i</sub></i> for baseflow, and three options <i>Q<sub>i</sub></i> for snow balance. All other processes needed for the model are used with one fixed option, i.e., convolution for surface and delayed runoff <i>R<sub>1</sub></i> and <i>S<sub>1</sub></i>, respectively, Potential melt <i>T<sub>1</sub></i>, and Percolation <i>U<sub>1</sub></i>. The remaining processes also have only one option but none of them contains tunable parameters. They are merged to a "remaining" process <i>V<sub>1</sub></i>. The Raven model parameters <i>x<sub>1</sub></i> to <i>x<sub>30</sub></i> are listed right of the process options. Details about the chosen process options can be found in Appendix C Table C.1, and details on the model parameters and their ranges in Appendix C Table C.2 in our publication.
    </figcaption>
    </font>
</figure>


## Benchmark model



## Salmon River catchment using RAVEN hydrologic modeling framework

## MOPEX 12 using RAVEN hydrologic modeling framework