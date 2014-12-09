# Simulation Keyword Dictionary

**Note:** This is taken from the TeX manual and should be updated to reflect
the current state of the code.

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

A complete list of all commands employed including default values are placed in
the file `~sim_write_def[\sim_name_def\{sim_input.out}]`.


## `~sim_gen_def`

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

  Fundamental or smallest time step. If no multiple time step integration is
  used, then this is *the* time step.

* `\temperature{300}`

  Atomic temperature. This is the temperature used for velocity rescaling,
  velocity resampling, thermostatting, etc.

* `\pressure{0}`

  Pressure of system in bar. Only used for simulations in the NPT ensembles.

* `\num_proc_tot{1}`

  If running the code on a parallel platform, this keyword must be set to the
  total number of processors requested.

* `\num_proc_forc{1}`

  If running the code on a parallel platform, this keyword must be set to the
  number of processors requested for classical force level parallelization.

* `\num_proc_beads{1}`

  If running the code on a parallel platform, this keyword must be set to the
  number of processors requested for path-integral bead level parallelization.


## `~sim_run_def`

* `\init_resmp_atm_vel{on,*off*}`

  If turned on, atomic velocities are initially sampled/resampled from a
  Maxwell distribution

* `\resmpl_frq_atm_vel{0}`

  Atomic velocities are resampled with a frequency equal to the number in the
  curly brackets. A zero indicates no resampling is to be done.


* `\init_rescale_atm_vel{on,*off*}`

  If turned on, atomic velocities are initially rescaled to preset temperature.

* `\rescale_frq_atm_vel{0}`

  Atomic velocities are rescaled to desired temperature with a frequency equal
  to the number in the curly brackets. A zero indicates no resampling is to be
  done.

* `\init_rescale_atm_nhc{on,*off*}`

  If turned on, atomic thermostat velocities are initially rescaled to preset
  temperature.

* `\zero_com_vel{yes,*no*}`

  If set to yes, the center of mass velocity is initially set to 0.

* `\respa_steps_lrf{0}`

  Number of short time steps to be taken between long range force updates. A
  zero indicates long range forces are updated every step.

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
  that the tolerance has not yet been reached is printed out and iteration
  stops.

* `\group_con_tol{1.0e-6}`

  Group constraint method is iterated to a tolerance given in curly brackets.


## `~sim_nhc_def`

* `\atm_nhc_tau_def{1000}`

  Time scale (in femtoseconds) on which the thermostats should evolve.
  Generally set to some characteristic time scale in the system.

* `\init_resmp_atm_nhc{on,*off*}`

  If turned on, atomic thermostat velocities will be initially resampled from a
  Maxwell distribution.

* `\atm_nhc_len{2}`

  Number of elements in the thermostat chain.  Generally 2-4 is adequate.

* `\respa_steps_nhc{2}`

  Number of individual Suzuki/Yoshida factorizations to be employed in
  integration of the thermostat variables. Only increase if energy conservation
  not satisfactory with default value.

* `\yosh_steps_nhc{1,*3*,5,7}`

  Order of the Suzuki/Yoshida integration scheme for the thermostat variables.
  Only increase if energy conservation not satisfactory with default value.

* `\resmpl_atm_nhc{0}`

  Atomic thermostat velocities will be resampled with a frequency specified in
  the curly brackets.  A zero indicates no resampling of thermostat velocities.

* `\respa_xi_opt{*1*,2,3,4}`

  Depth of penetration of thermostat integration into multiple time step
  levels.  Larger numbers indicate deeper penetration. A one indicates
  thermostat variables are updated at the beginning and end of every step (XO
  option).


## `~sim_write_def`

* `\sim_name{sim_input.out}`

  A complete list of all commands specified and defaults used.

* `\write_screen_freq{1}`

  Output information to screen will be written with a frequency specified in
  curly brackets.

* `\write_dump_freq{1}`

  The restart file of atomic coordinates and velocities, etc. will be written
  with a frequency specified in curly brackets.

* `\write_inst_freq{1}`

  Instantaneous averages of energy, temperature, pressure, etc. will be written
  to the instantaneous file with a frequency specified in curly brackets.

* `\write_pos_freq{100}`

  Atomic positions will be appended to the trajectory position file with a
  frequency specified in curly brackets.

* `\write_vel_freq{100}`

  Atomic velocities will be appended to the trajectory velocity file with a
  frequency specified in curly brackets.

* `\sim_name{sim_input.out}`

  Name of file containing all keywords, both user set a default.

* `\out_restart_file{sim_restart.out}`

  Name of the restart (dump) file containing final atomic coordinates and
  velocities.

* `\in_restart_file{sim_restart.in}`

  Name of the file containing initial atomic coordinates and velocities for
  this run.

* `\instant_file{sim_instant.out}`

  File to which instantaneous averages are to be written.

* `\atm_pos_file{sim_atm_pos.out}`

  Trajectory position file name.

* `\atm_vel_file{sim_atm_vel.out}`

  Trajectory force file name.

* `\atm_force_file{sim_atm_force.out}`

  Trajectory velocity file name.

* `\conf_partial_file{sim_atm_pos_part.out}`

  Partial trajectory position file name.

* `\mol_set_file{sim_atm_mol_set.in}`

  Name of file containing instructions on how to name and build molecules.
  Detailed instructions on contents of this file given elsewhere.

* `\write_force_freq{1000000}`

  Atomic forces are written to the trajectory force file with a frequency
  specified in the curly brackets.

* `\screen_output_units{*au*,kcal_mol,kelvin}`

  Output information is written to the screen in units specified in curly
  brackets.

* `\conf_file_format{*binary*,formatted}`

  Trajectory files are written either in binary or formatted form.

* `\conf_partial_limits{1,0}`

  Two numbers specifying the first and last atoms to be written to the partial
  trajectory position file.


## ~sim_list_def

* `\neighbor_list{no_list,*ver_list*,lnk_list}`

  Type of neighbor list to use. Optimal scheme for most systems: `\ver_list`
  with a `\lnk_lst` update type.

* `\update_type{*lnk_lst*,no_list}`

  Update the verlet list using either no list or a link list.

* `\verlist_skin{1}`

  Skin depth added to verlet list cutoff. Needs to be optimized between extra
  neighbors added and average required update frequency.

* `\brnch_root_list_opt{on,*off}`

  If turned on, then the neighbor list is updated using the branch-root scheme.

* `\brnch_root_list_skin{0}`

  Skin depth added to the branch root list.

* `\brnch_root_cutoff{1.112}`

  Cutoff for branch root scheme.

* `\lnk_cell_divs{7}`

  Number of link cell divisions in each dimension. Needs to be optimized if
  used either as list type or update type.


## `~sim_class_PE_def`

* `\ewald_kmax{7}`

  Maximum length of k-vectors used in evaluating Ewald summation for
  electrostatic interactions.

* `\ewald_alpha{7}`

  Size of real-space damping (screening) parameter in Ewald sum.

* `\ewald_respa_kmax{0}`

  Maximum length of k-vectors used in long range force RESPA integration.

* `\ewald_pme_opt{on,*off*}`

  If turned on, then electrostatic interactions are evaluated using the smooth
  particle mesh method. Its use is recommended.

* `\ewald_kmax_pme{7}`

  Maximum length of k-vectors used in evaluating Ewald summation for
  electrostatic interactions via the smooth particle mesh method.

* `\ewald_interp_pme{4}

  Order of mesh interpolation in the smooth particle mesh Ewald method.

* `\ewald_respa_pme_opt{on,*off*}`

  If turned on, then long range force RESPA is used in conjunction with the
  smooth particle mesh method.

* `\ewald_respa_interp_pme{4}`

  Order of mesh interpolation in the smooth particle mesh Ewald method used
  with RESPA.

* `\sep_VanderWaals{on,*off`}`

  If turned on, then the VanderWaals component of the *inter*molecular
  interaction energy is printed separately to screen.

* `\inter_spline_pts{2000}`

  Number of spline points used *inter*molecular interaction potential and
  derivative.


## `~sim_vol_def`

* `\volume_tau{1000}`

  Time scale of volume evolution under constant pressure (NPT_I or NPT_F) in
  femtoseconds.

* `\volume_nhc_tau{1000}`

  Time scale of volume heat bath evolution under constant pressure in
  femtoseconds.


## `~sim_cp_def`

* `\cp_e_e_interact{*on*,off}`

  Electron-electron interactions can be turned off for 1e problems.

* `\cp_dft_typ{*lda*,lsda,gga_lda,gga_lsda}`

  Density function type where gga mean gradient corrections are on.

* `\cp_vxc_typ{*pz_lda*,pw_lda,pz_lsda}`

  Exchange correlation function type.

* `\cp_ggax_typ{becke,pw91x,fila_1x,fil_2x,*off*}`

  Gradient corrected exchange function type.

* `\cp_ggac_typ{lyp,lypm1,pw91c,*off*}`

  Gradient corrected correlation function type.

* `\*cp_norb{full_ortho,norm_only,*off*}`

  Non-orthogonal orbitals option (see Tuckerman-Hutter-Parr. papers).

* `\cp_minimize_typ{*min_std*,min_cg,min_diis}`

  Minimization type, steepest descent, conjugate gradient or DIIS.

* `\cp_mass_tau_def{25}`

  CP fictitious dynamics time scale in femtoseconds.

* `\cp_energy_cut_def{2}`

  Plane wave expansion cutoff $E_g<=\hbar^2g^2/2m_e$

* `\cp_mass_cut_def{2}`

  Renormalize CP masses for $E_g<=\hbar^2g^2/2m_e$ Rhydberg.

* `\cp_fict_KE{1000}`

  Energy give to the plane waves to create the Born-Oppenheimer surface with
  there fake dynamics

* `\cp_ptens{on,*off*}`

  Evaluate the pressure tensor. 

* `\cp_init_orthog{on,*off*}`

  Orthogonalize the states at the start.

* `\cp_orth_meth{*gram_schmidt*,lowdin}`

  Orthogonalize using Gram-Schmidt or Lowdin.

* `\cp_restart_type{*gen_wave*,initial,restart_pos,restart_posvel,restart_all}`

  Start the run by generating sum guess to the states, ...

* `\cp_para_typ{hybrid,*full_g*}`

  Parallelize the g-vectors or use a hybrid state/g-vector scheme.


## `~sim_pimd_def`

`\path_int_beads{1}`

Number of path integral beads.

`\path_int_md_typ{staging,centroid}`

Path integral molecular dynamics type, staging or centroid/normal mode.
Staging gives the fastest equilibration.

`\path_int_gamma_adb{1}`

Path integral molecular dynamics type adiabaticity parameter. Employed with the
centroid option to give approx. to quantum dynamics.

`\respa_steps_pimd{1}`

Path integral bead respa steps.

`\initial_spread_size{1}`

In growing cyclic initial paths, what is the how large do you want their
diameter or spread in Angstroms.

`\initial_spread_opt{on,*off*}`

Do you want initial paths grown for you?
