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
| `output_traj_pdb [string]` | Takes the filename in which to write .pdb trajectory file every corrtime. Default `traj.pdb`. |
| `draw_box_option [on|off]` | Enables creation of the simulation box in the `restart_pdb` and `output_traj_pdb` files. Default `on`.|
| `restart_pdb [string]` | Filename for the restart `input_atoms` file generated at each corrtime. Default `restart.pdb`. |
| `thermo_output [string]` | Takes the filename in which to write thermodynamic data at each corrtime: energy, temperature, pressure, etc. Default `thermo.dat` |
| `potential_form [lj | ljes | ljespolar ]` | Dictates which functions to use for potential energy and force (MD only) calculations: lj=Lennard-Jones repulsion-dispersion; es=Ewald electrostatics; polar=polarization energy|
| `rd_lrc [on|off]` | Enables Lennard-Jones long-range corrections to the potential energy. Turn off if your system is not periodic. Default `on`.|
| `ewald_es [on|off]` | Enables Ewald-method calculation of electrostatic energy/force. Turn off if your system is not periodic. Default `on`.|
| `sorbate_name` [string] | Allows user-selected sorbate model for Monte Carlo (you need not include the sorbate in the `input_atoms` file if this is used).|
| `pdb_traj_option [on|off]` | Enables PDB trajectory output in `output_traj_pdb` filename. Default on.|
| `com_option [on|off]` | Enables on-the-fly center-of-mass calculation which adds a `COM` atom to the output files in each frame. Default off.|
| `pdb_long` [on|off]` | Enables long (%8.6f instead of %8.3f) output for greater precision on atom coordinates. Do NOT enable if you plan to view .pdb output in VMD. Default `off`.|

## Monte Carlo ONLY
| `rotate_option [on|off]` | Enables rigid-body molecular rotations for movable molecules. Default on. |

## Molecular Dynamics ONLY

