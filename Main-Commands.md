All of these commands would go in the mcmd input file, which would be run by, e.g.
`./mcmd_executable myinput.inp`

| **Command**                                    | **Description**                                                                                   |
|:-----------------------------------------------|:--------------------------------------------------------------------------------------------------|
| `jobname [string]` | The job's name. Default `default_jobname` |
| `mode [mc | md]` | mc for Monte Carlo; md for Molecular Dynamics. NO DEFAULT. |
| `checkpoints_option [on | off]` | Displays checkpoints from code with relevant timing info (for debugging). Default `off`. |
| `ensemble [nve | nvt | npt | uvt]` | Thermodynamic ensemble. Note Molecular Dynamics only supports `nvt`. NO DEFAULT. |
| `input_atoms [string]` | Takes the filename of input atoms. This is optional ONLY for Monte Carlo when `sorbate_name` is also supplied. |
| `output_traj [string]` | Takes the filename in which to write .xyz trajectory file every corrtime. Default `traj.xyz`. |
| `output_traj_pdb [string]` | Takes the filename in which to write .pdb trajectory file every corrtime. Default `traj.pdb`. This file will include a unit-cell box drawn in.|
| `thermo_output [string]` | Takes the filename in which to write thermodynamic data at each corrtime: energy, temperature, pressure, etc. Default `thermo.dat` |
| `potential_form [lj | ljes | ljespolar ]` | Dictates which functions to use for potential energy and force (MD only) calculations: lj=Lennard-Jones repulsion-dispersion; es=Ewald electrostatics; polar=polarization energy|
| `sorbate_name` [string] | Allows user-selected sorbate model for Monte Carlo (you need not include the sorbate in the `input_atoms` file if this is used).|

