We recommend [Visual Molecular Dynamics](http://www.ks.uiuc.edu/Development/Download/download.cgi?PackageName=VMD)  (VMD) for visualization of simulations, although the output is compatible with other software like [Ovito](https://ovito.org/index.php/download), [Avogadro](https://avogadro.cc/) and others.

The trajectory and restart files output from simulations can be viewed in VMD via the command line:

`vmd traj.xyz`, or
`vmd -pdb restart.pdb`

To view a trajectory with a changing number of particles, use the command `topo readvarxyz traj.xyz` in VMD.