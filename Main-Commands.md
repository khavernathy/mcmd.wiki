All of these commands would go in the mcmd input file, which would be run by, e.g.
`./mcmd_executable myinput.inp`

| **Command**                                    | **Description**                                                                                   |
|:-----------------------------------------------|:--------------------------------------------------------------------------------------------------|
| `jobname [string]` | The job's name. Default `default_jobname` |
| `mode [mc | md]` | mc for Monte Carlo; md for Molecular Dynamics. NO DEFAULT. |
| `checkpoints_option [on | off]` | Displays checkpoints from code with relevant timing info (for debugging). Default `off`. |
| `ensemble [nve | nvt | npt | uvt]` | Thermodynamic ensemble. Note Molecular Dynamics only supports `nvt`. NO DEFAULT. |
| `input_atoms [string]` | Takes the filename of input atoms. This is optional ONLY for Monte Carlo when `sorbate_name` is also supplied. |
| `output_traj [string]` | Takes the filename in which to write .xyz trajectory file. Default `traj.xyz`. |
| `output_traj_pdb [string]` | Takes the filename in which to write .pdb trajectory file. Default `traj.pdb`. This file will include a unit-cell box drawn in.|

