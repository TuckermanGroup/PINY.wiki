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


### Section `\~sim_run_def`

* `\init_resmp_atm_vel{on,*off*}`

  If turned on, atomic velocities are initially sampled/resampled from a
  Maxwell distribution

* `\resmpl_frq_atm_vel{0}`

  Atomic velocities are resampled with a frequency equal to the number in the
  curly brackets. A zero indicates no resampling is to be done.


* `\init_rescale_atm_vel{on,*off*}`

  If turned on, atomic velocities are initially rescaled to preset temperature.

* `\rescale_frq_atm_vel{0}`

  Atomic velocities are rescaled to desired temperature with a frequency equal to
  the number in the curly brackets. A zero indicates no resampling is to be
  done.

* `\init_rescale_atm_nhc{on,*off*}`

  If turned on, atomic thermostat velocities are initially rescaled to preset
  temperature.

* `\zero_com_vel{yes,*no*}`

  If set to yes, the center of mass velocity is initially set to 0.

* `\respa_steps_lrf{0}`

  Number of short time steps to be taken between long range force updates. A zero
  indicates long range forces are updated every step.

* `\respa_rheal{1}`

  If `\respa_steps_lrf` is not zero, then the long range and short range forces
  are both switched off in space with a switching function of healing length
  given in the curly brackets.

* `\respa_steps_torsion{0}`

  Number of short time steps to be taken between updates of torsional forces. A
  zero indicates torsional forces are updated every step.

* `\respa_steps_intra{0}`

  Number of short time steps to be taken between updates of /intermolcular/
  forces. A zero indicates intermolecular forces are updated every step.

* `\shake_tol{1.0e-6}`

  Constraints not treated by the group constraint method are iterated to a
  tolerance given in curly brackets.

* `\rattle_tol{1.0e-6}`

  Time derivative of constraints not treated by the group constraint method are
  iterated to a tolerance given in curly brackets.

* `\max_constrnt_iter{200}`

  Maximum number of iterations to be performed on constraints before a warning
  that the tolerance has not yet been reached is printed out and iteration stops.

* `\group_con_tol{1.0e-6}`

  Group constraint method is iterated to a tolerance given in curly brackets.