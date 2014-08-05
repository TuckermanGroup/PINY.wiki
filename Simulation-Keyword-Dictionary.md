## Simulation Keyword Dictionary

**Note:** This is taken from the TeX manual and should be updated to reflect the current state of the code.

The following commands may be specified in the simulation setup file:

* `~sim_gen_def`
* `~sim_run_def`
* `~sim_nhc_def`
* `~sim_write_def`
* `~sim_list_def`
* `~sim_class_PE_def`
* `~sim_vol_def`
* `~sim_cp_def`
* `~sim_pimd_def`

A complete list of all commands employed including default
values are placed in the file `~sim_write_def[\sim_name_def\{sim_input.out}]`.


### Section `~sim_gen_def`

* `\simulation_typ{*md*,minimize,debug ...}`

  Perform a molecular dynamics, minimization, pimd, cp cp_pimd, cp_wave,
  cp_wave_pimd, cp_min, cp_wave_min, cp_wave_min_pimd, debug, debug_cp_pimd,
  debug_cp, debug_pimd. Here CP indicates Car-Parrinello and PIMD denotes path
  integral molecular dynamics.

* `\ensemble_typ{*nve*,nvt,npt_i,npt_f}`

  Use the statistical ensemble specified in the curly brackets.

* `\minimize_typ{*min_std*,min_cg,min_diis}`

  Perform a minimization run using the method specified in curly brackets:
  * `min_std` --- Steepest descent.
  * `min_cg` --- Conjugate gradient.
  * `min_diis` --- Direct inversion in the iterative subspace.

* `\annealing{1}`

  Perform an annealing run using a scaling factor specified in curly brackets.

* `\restart_type{*initial**, restart_pos,restart_posvel,restart_all}`

  Option controlling how the coordinate input file is read in:
  * `initial` --- Start using {\it initial} format with atomic positions
    in Angstroms.
  * `restart_pos` --- Restart only the atomic positions. Velocities and
    thermostat velocities (if used) are sampled from a Maxwell distribution.
  * `restart_posvel` --- Restart both atomic position and atomic velocities.
    Thermostat velocities (if used) are sampled from a Maxwell distribution.
  * `restart_all` --- Restart atomic positions, velocities, and thermostat
    velocities (if used).

* `\num_time_step{0}`

  Total number of time steps for this run.

* `\time_step{1}`

  Fundamental or smallest time step. If no multiple time step integration
  is used, then this is *the* time step.

* `\temperature{300}`

  Atomic temperature. This is the temperature used for velocity rescaling,
  velocity resampling, thermostatting, etc.

* `\pressure{0}`
  
  Pressure of system. Only used for simulations in the NPT ensembles.

* `\num_proc_tot{1}`
  
  If running the code on a parallel platform, this keyword must be set
  to the total number of processors requested.

* `\num_proc_forc{1}`

  If running the code on a parallel platform, this keyword must be set to the
  number of processors requested for classical force level parallelization.

* `\num_proc_beads{1}`

  If running the code on a parallel platform, this keyword must be set to the
  number of processors requested for path-integral bead level parallelization.


### Section \~sim_run_def

* `\init_resmp_atm_vel{on,*off*}`

  If turned on, atomic velocities are initially sampled/resampled from a
  Maxwell distribution.
