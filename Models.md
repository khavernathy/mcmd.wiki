MCMD has built-in gas-molecule models for easy simulations of different sorbates.

All of the models can be found in <a href="https://github.com/khavernathy/mcmd/blob/master/src/system_functions.cpp">the source code</a>, starting at line ~357.

They're used just like this (in your input file): <br />
`sorbate_name h2_buch`

Or, for multi-sorbate simulation: <br />
`sorbate_name h2_bss co2_phast ch4_9site water`<br />
`sorbate_fugacities 0.7 0.3 1.0 2.5`

| **Model**                                    | **Description**                                                                                   | **Number of sites**                                                                                   |
|:-----------------------------------------------|:--------------------------------------------------------------------------------------------------|:--------------------------------------------------------------------------------------------------|
| **Hydrogen** | |
| h2_buch | The Buch model for hydrogen. It's single-site; super basic. Repulsion-dispersion parameters only. |
| h2_dl | The Darkrim-Levesque model for hydrogen. Includes electrostatics. |
| h2_bss | The Belof/Stern/Space model for hydrogen. Includes electrostatics. |
| h2_bssp | The Belof/Stern/Space polarizable model for hydrogen. Includes polarization parameters. |
| | |
| **Noble gases** | |
| he | A single-site RD-only model for Helium, useful for theoretical determination of pore volume. |
| he_hogan | RD/polar model for He |
| ne_hogan | RD/polar model for Ne |
| ar_hogan | RD/polar model for Ar |
| kr_hogan | RD/polar model for Kr |
| xe_hogan | RD/polar model for Xe |
| | |
| **Carbon Dioxide** | |
| co2_phast | A carbon-dioxide model developed by Cioce et al. Includes electrostatics. |
| co2_phast* | Same but with polarization. |
| co2_trappe | The TraPPE model for CO2. No polarization. |
| co2_becker | A polarizable CO2 model built off of TraPPE, 2017. |
| | |
| **Nitrogen** | |
| n2_mcquarrie | Donald McQuarrie's single-site RD-only nitrogen model. |
| n2_trappe | The Nitrogen model from TraPPE. RD/ES only. |
| | |
| **Oxygen** | |
| o2 | TraPPE model for oxygen. RD+ES. |
| | |
| **Ammonia** | |
| nh3 | TraPPE model for Ammonia. RD+ES |
| | |
| **Methane** | |
| ch4_trappe | The TraPPE model for methane. Single site. |
| ch4_9site | Our methane model, by Cioce et al., with ES |
| ch4_9site* | Our polarizable methane model, by Cioce et al. |
| | |
| **Acetylene** | |
| c2h2 | Our acetylene model, Hogan et al. |
| c2h2* | Same, polarizable. |
| | |
| **Ethylene** | |
| c2h4 | Our ethylene model, Hogan et al. |
| c2h4* | Same, polarizable. |
| c2h4_trappe | TraPPE model for ethylene (RD only) |
| | |
| **Ethane** | |
| c2h6 | Our ethane model, Hogan et al. |
| c2h6* | Same, polarizable. |
| c2h6_trappe | TraPPE model for ethane (RD only) |
| | |
| **Water** | |
| h2o_tip3p | The TIP3P water model. |
| h2o_tip4p | The TIP4P water model. |
| h2o_roney | Ben Roney's polarizable water model. |
| h2o_pol3 | The Pol3 polarizable water model. |
| | |
| **Methanol** | |
| ch3oh | Franz methanol model. |
| | |
| **Ethanol** | |
| c2h5oh | Franz ethanol model. |
| | |
| **Benzene** | |
| c6h6 | TraPPE 6-site benzene model. RD-only. |
| c6h6_9site | TraPPE 9-site benzene model. RD and electrostatics. |
| | |
| **Cyclohexane** | |
| c6h12 | TraPPE 6-site cyclohexane model. RD-only. Warning: uses CCCBDB CSD/cc-pvDZ geometry (not TraPPE bond-angles). |
| **Octane** | |
| octane | TraPPE 8-site C818 model. |