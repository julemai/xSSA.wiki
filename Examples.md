We provide some examples for the Extended Sobol' Sensitivity Analysis xSSA method that is not only able to estimate parametric sensitivities but also the sensitivity of process options and processes. We use the examples used in our <a href="https://doi.org/10.5194/hess-2020-215"> publication</a>:
1. [Benchmark model](#benchmark-model) (Setup A and B in Figure 1)
2. [Salmon River catchment using RAVEN hydrologic modelling framework](#salmon-river-catchment-using-raven-hydrologic-modeling-framework) (Setup C in Figure 1)

<figure>
    <p align="center">
    <img src="https://github.com/julemai/xSSA/wiki/images/figures/figure_1.png" width="70%" height="70%" />
    </p>
    <font size="1">
    <figcaption width="50%"> <b>Figure 1</b>: The three model setups used in this study. The first two serves as a artificial benchmark model since sensitivities of parameters, process options and processes can be derived analytically. The benchmark examples consists of three processes: <i>A</i>, <i>B</i>, and <i>C</i> (<i>D</i>, <i>E</i>, and <i>F</i>). The three processes are connected through <i>A * B + C</i> (<i>D * E + F</i>) to obtain the hypothetical model outputs. Processes <i>A</i> (<i>D</i>) and <i>C</i> (<i>F</i>) have two options, process <i>B</i> (<i>E</i>) has three. The parameters <i>x<sub>i</sub></i> required for each process option are listed right of the respective process options. Each parameter of the disjoint-parameter benchmark model (A) appears in exactly one process option (disjoint parameters) while in the more advanced benchmark model (B) parameters <i>x<sub>1</sub></i> and <i>x<sub>3</sub></i> appear in multiple process options and processes. The process formulations can be found in Eq.s 3 to 9 and Eq.s 10 to 16. (C) The third setup is used for a sensitivity analysis of the hydrologic modeling framework Raven. The three options <i>M<sub>i</sub></i> are used for the infiltration process, three options <i>N<sub>i</sub></i> for quickflow, two options <i>O<sub>i</sub></i> for evaporation, two options <i>P<sub>i</sub></i> for baseflow, and three options <i>Q<sub>i</sub></i> for snow balance. All other processes needed for the model are used with one fixed option, i.e., convolution for surface and delayed runoff <i>R<sub>i</sub></i> and <i>S<sub>i</sub></i>, respectively, potential melt <i>T<sub>i</sub></i>, percolation <i>U<sub>i</sub></i>, rain-snow partitioning <i>V<sub>i</sub></i>, and precipitation correction <i>W<sub>i</sub></i>. The remaining processes also have only one option but none of them contains tunable parameters. They are merged to a "remaining" process <i>X<sub>i</sub></i>. The Raven model parameters <i>x<sub>1</sub></i> to <i>x<sub>35</sub></i> are listed right of the process options. Details about the chosen process options can be found in Appendix C Table C1, and details on the model parameters and their ranges in Appendix C Table C2 of our <a href="https://doi.org/10.5194/hess-2020-215"> publication</a>.
    </figcaption>
    </font>
</figure>


## Benchmark model

The two benchmark models with disjoint parameters (Figure 1A) and shared parameters (Figure 1B) are using three artificial processes with 2 to 3 process options. The example codes are [here](https://github.com/julemai/xSSA/tree/master/examples/scripts). The parameter ranges are given in `examples/data_in/data_model/benchmark/parameters.txt`. 

To run the Extended Sobol' Sensitivity Analysis xSSA you just need to execute the script `__run_benchmark_DVM.py` or `__run_benchmark_xSSA.py`. The first will run the analysis using the approach of the Discrete Value Method (DVM; Baroni and Tarantola, 2014) while the second one is the method proposed here (xSSA; Mai et al. 2020). Both will run the analysis using a range of Sobol' reference parameter sets K (50, 100, 200, 500, 1000, 2000, 5000, 10000, 20000, 50000, 100000). The results will be saved in a Pickle file in the folder `examples/data_out/benchmark/results_<setup>-benchmark-model_<method>.pkl` where `<setup>` is either "disjoint" (Figure 1A) or "shared" (Figure 1B) and `<method>` is either "DVM" or "xSSA". 

```(python)
python __run_benchmark_DVM.py 
python __run_benchmark_xSSA.py 
```

The script will run the analysis for the weighted model if `do_weighted_model = True` in `__run_xSSA.py` (line 62). It will also analyze the 12 individual models that can be setup with the combinations of different process options if `do_individual_models = True` in `__run_xSSA.py` (line 63). The numerical Sobol' indexes will be compared to the theoretical values that were derived using Mathematica. The error is converging to zero with increasing numbers of reference parameter sets _K_ (specified through option `-n`).

<figure>
    <p align="center">
    <img src="https://github.com/julemai/xSSA/wiki/images/figures/figure_4.png" width="70%" height="70%" />
    </p>
    <font size="1">
    <figcaption width="50%"> <b>Figure 2</b>: Error between xSSA approximated and analytically-derived theoretical Sobol' sensitivity index estimates <i>S<sub>i</sub><sup>(appr)</sup></i> and <i>S<sub>i</sub><sup>(theo)</sup></i>, respectively. The errors are derived for the main Sobol indexes <i>S<sub>i</sub></i> and the total Sobol indexes <i>ST<sub>i</sub><sup>(appr)</sup></i>. The analyses were performed for (A,B) model parameters, (C,D) process options, and (E,F) processes of the shared-parameter benchmark model (Figure 1B). The analyses are performed using increasing numbers of Sobol' references sets <i>K</i>. Note that the x-axis is in logarithmic scale.
    </figcaption>
    </font>
</figure>

## Salmon River catchment using RAVEN hydrologic modeling framework

As a real world example we analyzed the hydrologic modelling framework RAVEN with its flexibility regarding model structure. The example catchment we used is the Salmon River in British Columbia, Canada (Figure 3). The Salmon River catchment located in the Canadian Rocky Mountains in British Columbia is selected as the study watershed. The domain is depicted in Figure 3A and was chosen only for the purpose of demonstrating the proposed method. The catchment drains towards a Water Survey Canada (WSC) streamflow gauge station near Prince George (WSC ID 08KC001; latitude 54.09639&#x00B0;N, latitude -122.67972&#x00B0;W, elevation 606m) and has continuous data since 1953. The 4230 km<sup>2</sup> large, low-human impacted catchment is mainly evergreen needleleaf forested (83% of whole domain) on a loamy (63%) and loamy sandy (25%) soil (Fig. 3C and Fig. 3D).

<figure>
    <p align="center">
    <img src="https://github.com/julemai/xSSA/wiki/images/figures/figure_2.png" width="70%" height="70%" />
    </p>
    <font size="1">
    <figcaption width="50%"> <b>Figure 3</b>: (A) Location of the Salmon River catchment (red polygon) in British Columbia, Canada. The watershed is 4230 km<sup>2</sup> and located around 700 km north of Vancouver. It is located in the Rocky Mountains with an elevation of 606 m above sea level at the streamflow gauge station of the Salmon River (08KC001). (B) The average monthly mean temperatures (red line) and average monthly precipitation is divided into rain (dark blue) and snow (light blue). Maps of (C) the four soil types based on the Harmonized World Soil Data (HWSD; 30'') (Nachtergaele et al., 2010) and (D) four land cover types based on the MCD12Q1 MODIS/Terra+Aqua Land Cover (500m) (Friedl and Sulla-Menashe, 2015) of the Salmon River catchment are provided. The colors indicate different soil and land use classes.
    </figcaption>
    </font>
</figure>
<div class="paragraph"><p><br></p></div>

We selected several options for different processes in RAVEN for this study (Figure 1C). In total 108 discrete models can be setup with these options while the choice of the first option for each process resembles the HMETS model. The Raven setup is using three artificial processes with 2 to 3 process options (see Figure 1C). The example codes are [here](https://github.com/julemai/xSSA/tree/master/examples/scripts). The parameter ranges are given in `examples/data_in/data_model/08KC001/parameters.txt`. Raven needs five setup files (*.rvi, *.rvp, *.rvt, *.rvh, and *.rvc) that contain parameters and derived parameters. The template files are encoded in `raven_templates.py` and will be used to fill in sampled parameters. The script `raven_common.py` contains helper routines needed to run the model.

To run the Extended Sobol' Sensitivity Analysis xSSA you just need to execute the script `__run_xSSA.py`. It will run the analysis using 1000 Sobol' reference parameter sets if not otherwise specified (option `-n`). If you want to save the model runs in a Pickle file, use option `-o` and set it to `"pkl"`. If you want to save the model runs in a NetCDF file, use option `-o` and set it to `"nc"`.  The user also needs to assign a basin ID (`-i`) which is primarily used to create unique folder names in the temporary directory but also to obtain basin metadata from the provided file `basin_physical_characteristics.txt`.

```(python)
# takes about 24 hours (results used for publication)
python __run_xSSA.py -n 1000 -o "nc"  -i "08KC001"

# takes about 10 min (good for some testing but do not rely on Sobol' indexes derived)
python __run_xSSA.py -n 10 -o "nc"  -i "08KC001"
```

The results will be stored in a Pickle or NetCDF file (depending on what you set for `-o`). The file will be located in `examples/data_out/08KC001/results_nsets1000.nc`.

**Please note**:
* You need to provide a Raven executable in the setup folder `examples/data_in/data_model/08KC001/Raven.exe`.
* The analysis using K=1000 Sobol' reference sets **takes about 24 hours**. Maybe start with setting `-n 10`.

<figure>
    <p align="center">
    <img src="https://github.com/julemai/xSSA/wiki/images/figures/figure_5.png" width="70%" height="70%" />
    </p>
    <font size="1">
    <figcaption width="50%"> <b>Figure 4</b>: Results of the Sobol' sensitivity analysis of the hydrologic modeling framework Raven. (A) The sensitivities of 35 model parameters (see Table C.2 in our <a href="https://doi.org/10.5194/hess-2020-215"> publication</a>) and 8 parameters <i>r<sub>i</sub></i> that are used to determine the weights of process options are estimated. The Sobol' sensitivity index estimates are determines also for (B) 19 process options and (C) the 11 processes. The different colors indicate the association of parameters and process options to the eleven processes. Parameters <i>x<sub>29</sub></i> and <i>x<sub>30</sub></i> are associated with several process options and are not colored but gray. The Sobol' main and total effects are shown (dark and light colored bars, respectively). All sensitivity index estimates shown are originally time-dependent and are aggregated as variance-weighted averages (Eq.s 15 and 16 of our <a href="https://doi.org/10.5194/hess-2020-215"> publication</a>). The average weights over the course of the year are shown in Figure 5.
    </figcaption>
    </font>
</figure>
<div class="paragraph"><p><br></p></div>

<figure>
    <p align="center">
    <img src="https://github.com/julemai/xSSA/wiki/images/figures/figure_6.png" width="70%" height="70%" />
    </p>
    <font size="1">
    <figcaption width="50%"> <b>Figure 5</b>: Results of the Sobol' sensitivity analysis of the hydrologic modeling framework Raven. The sensitivities of eleven processes are shown as their averages per day of the year (colored bars). The simulation period is 1991 to 2010. The sensitivities are normalized such that they sum up to 1.0 at every day of the year (Eq. 25 of our <a href="https://doi.org/10.5194/hess-2020-215"> publication</a>). The sensitivities are variance-weighted averages (Eq. 24 of our <a href="https://doi.org/10.5194/hess-2020-215"> publication</a>). The (average) weight of each day of the year is shown as a black line. The weights for every time step are determined by the average simulated discharge at this time step (<i>V(t)</i> in Eq. 24 of our <a href="https://doi.org/10.5194/hess-2020-215"> publication</a>). The time-aggregated sensitivity index estimates of the eleven processes is shown in Figure 4C.
    </figcaption>
    </font>
</figure>
<div class="paragraph"><p><br></p></div>

