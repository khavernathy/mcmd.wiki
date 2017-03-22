All of these commands would go in the mcmd input file, which would be run by, e.g.
`./mcmd_executable myinput.inp`

| **Command**                                    | **Description**                                                                                   |
|:-----------------------------------------------|:--------------------------------------------------------------------------------------------------|
| `jobname [string]` | The job's name. Default `default_jobname` |
| `mode [mc | md]` | mc for Monte Carlo; md for Molecular Dynamics. NO DEFAULT. |
| `checkpoints_option` [on | off]` | Displays checkpoints from code with relevant timing info (for debugging). Default `off`. |

