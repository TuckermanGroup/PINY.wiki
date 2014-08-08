**Note:** This is taken from the TeX manual and should be updated to reflect
the current state of the code.

# Molecule and Wave function Keyword Dictionary

The following commands maybe specified in the system setup file:

* `~molecule_def[]`
* `~wavefunc_def[]`
* `~bond_free_def[]`
* `~data_base_def[]`

## `~molecule_def`

* `\mol_name{}`

  The name of the molecule type.

* `\num_mol{}`

  The number of this molecule type you want in your system.

* `\num_residue{}`

  The number of residues in in this molecule type.

* `\mol_index{2}`

  This is the ``2nd'' molecule type defined in the system.

* `\mol_parm_file{}`

  The topology of the molecule type is described in this file.

* `\mol_text_nhc{}`

  The temperature of this molecule type. It may be different than the external
  temperature for fancy simulation studies in the adiabatic limit.

* `\mol_freeze_opt{*none*,all,backbone}`

  Freeze this molecule to equilibrate the system.

* `\hydrog_mass_opt{A,B}`

  Increase the mass of type A hydrogens where A is *off*, all, backbone or
  sidechain to B amu. This allows selective deuteration for example.

* `\hydrog_con_opt{*off*,all,polar}`

  Constrain all bonds to this type of hydrogen in the molecule.

* `\mol_nhc_opt{none,*global*,glob_mol,ind_mol,res_mol,atm_mol,mass_mol}`

  Nose-Hoover Chain option: Couple the atoms in this molecule to:
  * none: no thermostats.
  * global: the global thermostat.
  * glob_mol: a thermostat for this molecule type.
  * ind_mol: a thermostat for each molecule of this type. 
  * res_mol: a thermostat for each residue in each molecule.
  * atm_mol: a thermostat for each atom in each molecule.
  * mass_mol: a thermostat for each degree of freedom.

* `\mol_tau_nhc{}`

  Nose-Hoover Chain time scale in femtoseconds for this molecule type.


## `~wavefunc_def`

* `\nstate_up{1}`

  Number of spin up states in the spin up electron density.

* `\nstate_dn{1}`

  Number of spin down states in the spin down electron density.

* `\cp_nhc_opt{*none*,global,glob_st,ind_st,mass_coef}`

  Nose-Hoover Chain coupling option. The plane wave coefs are coupled to
  * none: no thermostats.
  * global: a global coef thermostat.
  * glob\_st: a thermostat for spin up coefs or spin/down coefs. 
  * ind\_st: a thermostat for each state. 
  * mass\_coef: a thermostat for coef.

* `\cp_tau_nhc{25}`

  Nose-Hoover Chain coupling time scale.


## `~bond_free_def`

* `\atom1_moltyp_ind{}`

  Index of molecule type to which atom 1 belongs.

* `\atom2_moltyp_ind{}`

  Index of molecule type to which atom 2 belongs.

* `\atom1_mol_ind{}`

  Index of the molecule of the specified molecule type 
  to which atom 1 belongs.

* `\atom2_mol_ind{}`

  Index of the molecule of the specified molecule type 
  to which atom 2 belongs.

* `\atom1_residue_ind{}`

  Index of the residue in the molecule to which atom 1 belongs.

* `\atom2_residue_ind{}`

  Index of the residue in the molecule to which atom 2 belongs.

* `\atom1_atm_ind{}`

  Index of the atom 1 in the residue.

* `\atom2_atm_ind{}`

  Index of the atom 2 in the residue.

* `\eq{}`

  Equilibrium bond length in Angstrom.

* `\fk{}`

  Umbrella sampling force constant in K/Angstro${\rm m}^2$.

* `\rmin_hist{}`

  Min Histogram distance in Angstrom.

* `\rmax_hist{}`

  Max Histogram distance in Angstrom.

* `\num_hist{}`

  Number of points in the histogram.

* `\hist_file{}`

  File to which the histogram is printed.


## `~data_base_def`

* `\inter_file{}`

  File containing intermolecular interaction parameters.

* `\vps_file{pi_md.inter}`

  File containing pseudopotential interaction parameters.

* `\bond_file{pi_md.bond}`

  File containing bond interaction parameters.

* `\bend_file{pi_md.bend}`

  File containing bend interaction parameters.

* `\tors_file{pi_md.tors}`

* File containing torsion interaction parameters.

* `\onefour_file{pi_md.onfo}`

  File containing onefour interaction parameters.






# Topology Keyword Dictionary

The following commands maybe specified in the molecular topology and parameter
files:

* `~molecule_name_def[]`
* `~residue_def[]`
* `~residue_bond_def[]`
* `~residue_name_def[]`
* `~atom_def[]`
* `~bond_def[]`
* `~grp_bond_def[]`
* `~bend_def[]`
* `~bend_bnd_def[]`
* `~tors_def[]`
* `~onfo_def[]`
* `~residue_morph[]`
* `~atom_destroy[]`
* `~atom_create[]`
* `~atom_morph[]`


## `~molecule_name_def[]`

* `\molecule_name{}`

  Molecule name in characters.

* `\nresidue{}`

  Number of residues in the molecule.

* `\natom{}`

  Number of atoms in the molecule.


## `~residue_def[]`

* `\residue_name{}`

  Residue name in characters.

* `\residue_index{}`

  Residue index number (this is the third residue in the molecule).

* `\natom{}`

  Number of atoms in the residue (after morphing).

* `\residue_parm_file{}`

  Residue parameter file.

* `\residue_fix_file{}`

  File containing morphing instructions for this residue if any.


## `~residue_bond_def[]`

* `\res1_typ{}`

  Residue name in characters.

* `\res2_typ{}`

* Residue name in characters.

* `\res1_index{}`

  Numerical index of first residue.

* `\res2_index{}`

  Numerical index of second residue.

* `\res1_bond_site{}`

  Connection point of residue bond in residue 1.

* `\res2_bond_site{}`

  Connection point of residue bond in residue 2.

* `\res1_bondfile{}`

  Morph file for residue 1 (lose a hydrogen, for example).

* `\res2_bondfile{}`

  Morph file for residue 2 (lose an halogen atom, for example).


## `~residue_name_def[]`

* `\res_name{}`

  Name of the residue in characters.

* `\natom{}`

  Number of atoms in the residue


## `~atom_def[]`

* `\atom_typ{}`

  Type of atom in characters.

* `\atom_ind{}`

  This is the nth atom in the molecule. The number is used to 
  define bonds, bends, tors, etc involving this atom.

* `\mass{}`

  The mass of the atom in amu.

* `\charge{}`

  The charge on the atom in ``e''.

* `\valence{}`

  The valence of the atom.

* `\improper_def{0,1,2,3}`

  How does this atom like its improper torsion constructed (if any).

* `\bond_site_1{site,prim-branch,sec-branch\}`

  To what bond-site(s), character string, does this atom belong and where is it
  in the topology tree structure relative to the root (the atom that will bonded
  to some incoming atom).

  * Atom to be bonded =root atom (0,0).
  * 1st atom bonded to root atom (1,0).
  * 2nd atom bonded to root atom (2,0).
  * 1st atom bonded to 1st branch (1,1).
  * 2nd atom bonded to 1st branch (1,2).

* `\def_ghost1{index,coeff}`

  If the atom is a ghost (these funky sites that TIP4P type models have), it
  spatial position is constructed by taking linear combinations of the other
  atoms in the molecule specified by the index and the coef. A ghost can be
  composed of up to six other atoms (`ghost_1{}` ... `ghost_6{}`).


## `~bond_def[]`

* `\atom1{}`

  Numerical index of atom 1.

* `\atom2{}`

  Numerical index of atom 2.

* `\modifier{con,*on*,off}`

  The bond is active=on, inactive=off, or constrained=con.


## `~residue_morph[]`

Used to define a file which contains modifications to a given residue. It has
the same arguments as `~residue_name_def[]`.


## `~atom_destroy[]`

Used to destroy an atom in a residue morph file. Uses the same key words as
`~atom_def[]`.


## `~atom_create[]`

Used to create an atom in a residue morph file. Uses the same key words as
`~atom_def[]`.


## `~atom_morph[]`

Used to morph an atom in a residue morph file. Uses the same key words as
`~atom_def[]`.


# Potential Parameter Keyword Dictionary

The following commands maybe specified in the potential parameter files:

* `~inter_parm[]`
* `~bond_parm[]`
* `~bend_parm[]`
* `~tors_parm[]`
* `~onfo_parm[]`
* `~pseudo_parm[]`
* `~bend_bnd_parm[]`

## `~inter_parm[]`

`\atom1{}`

Atom type 1 (character data).

`\atom2{}`

Atom type 2 (character data).

`\pot_type{lennard-jones,williams,aziz-chen,null}`

Potential type: Williams is an exponential c6-c8-c10. Aziz-chen has a short
range switching function on the vanderwaals part.

`\min_dist{}`

Minimum interaction distance.

`\max_dist{}`

Spherical cutoff interaction distance.

`\res_dist{}`

Respa Spherical cutoff interaction distance.

`\sig{}`

Lennard-Jones parameter.

`\eps{}`

Lennard-Jones parameter.

`\c6{}`

Williams/Aziz-Chen Vdw parameter.

`\c8{}`

Williams/Aziz-Chen Vdw parameter.

`\c9{}`

Williams/Aziz-Chen Vdw parameter.

`\c10{}`

Williams/Aziz-Chen Vdw parameter.

`\Awill{}`

Williams/Aziz-Chen parameter ($A\exp(-Br-Cr^2)$).

`\Bwill{}`

Williams/Aziz-Chen parameter ($A\exp(-Br-Cr^2)$).

`\Cwill{}`

Williams/Aziz-Chen parameter ($A\exp(-Br-Cr^2)$).

`\rm_swit{}`

Williams/Aziz-Chen parameter controlling Vdw switching 
($f(r,r_m) = $).


## `~bond_parm[]`

* `\atom1{}`

  Atom type 1 (character data).

* `\atom2{}`

  Atom type 2 (character data).

* `\pot_type{*harmonic*,power-series,morse,null}`

  Potential type of bond.

* `\fk{}`

  Force constant of bond in K / Angstrom^2.

* `\eq{}`

  Equilibrium bond length in Angstrom.

* `\eq_res{}`

  Respa Equilibrium bond length in Angstrom.

* `\alpha{}`

  Morse parameter alpha in inverse Angstrom ($\phi(r) =
  d_0[\exp(-\alpha(r-r_0))-1]^2$).

* `\d0{}`

  Morse d0 in Kelvin ($\phi(r) = d_0[\exp(-\alpha(r-r_0))-1]^2$).


## `~pseudo_parm[]`

* `\atom1{}`

  Atom type in character data.

* `\vps_typ{local,kb,vdb,null}`

  Pseudopotential type: local, Kleinman-Bylander, Vanderbilt or null.

* `\vps_file{}`

  File containing the numerical generated pseudopotentials.

* `\n_ang{}`

  Number of angular momentum projection operators required.

* `\loc_opt{}`

  Which angular momentum pseudopotential is taken to be the local.


# Coordinate Input Files

At present the code will build topologies for the user. However, it will not
build coordinates. Therefore, the user must provide an initial input coordinate
file (see `\restart_type{initial}` and `\in_restart_file{sim_restart.in}`). The
first line of the restart file must contain the number of atoms, followed by a
one, followed by the number of path integral beads (usually 1). The code will
grow beads and only P=1 need be provided initially. The atoms positions then
follow in the order specified by the set file and the topology files. Finally,
at the bottom of the code the 3x3 simulation cell matrix must be specified.
The unit is Angstrom.

Example:

The molecular set file specifies 25 water molecules as molecule type 1 and 3
bromine atom as molecule type 2. The water parameter file is written as OHH,
i.e. oxygen is atom 1, hydrogen1 is atom 2, hydrogen2 is atom 3. Therefore, the
input file should have 25 OHH coordinates followed 3 bromines. If the box is a
square 25 Angstrom on edge then the last three lines of the file should be

```
25  0  0
 0 25  0
 0  0 25
```

