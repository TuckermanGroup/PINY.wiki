## Centroid molecular dynamics

To run partially adiabatic centroid molecular dynamics, we need to use the normal modes representation for coordinates, set the gamma parameter greater than one and disable the thermostat on the centroid. To avoid ergodicity issues, it is important to run multiple simulations starting from different configurations. This can be done for example by running a sequence of equilibrium PIMD simulations, each restarted from the previous one. The positions from the restart files can then be used together with randomized velocities to start independent centroid MD simulations.

Set the coordinate representation to normal modes using `~sim_pimd_def[\path_int_md_typ{centroid}]`.

Set the gamma parameter using `~sim_pimd_def[\path_int_gamma_adb{GAMMA}]`, where GAMMA is a floating point number greater than one.

Disable the centroid thermostat in the molecular set file. In the `~molecule_def` sections for all molecules, set `\mol_opt_nhc{none}`. The thermostats on the fluctuation degrees of freedom will be set as usual.