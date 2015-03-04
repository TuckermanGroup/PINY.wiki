**Note:** This is taken verbatim from the original text document in the source tree, I only added Markdown formatting.

The protocol how to set up the initial stage of the CPMD run.

1. run with dt=0.0125 for 10 steps
   * rescaling CP velocities every step.
   * rescaling atom velocities to keep T_atm at 3K every step.

2. run with dt=0.025 for 20 steps
   * rescaling CP velocities every step.
   * rescaling atom velocities to keep T_atm at 3K every step.

3. run with dt=0.05 for 20 steps
   * rescaling CP velocities every step
   * rescaling atom velocities to keep T_atm at 3K every step

4. run with dt=0.125 for 100 steps
   * rescaling CP velocities every 2 steps
   * annealing atom velocities to desired temperature.
