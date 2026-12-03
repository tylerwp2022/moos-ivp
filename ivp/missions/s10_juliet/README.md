# Juliet underwater vehicle simulation

Juliet runs one simulated UUV with `uSimMarineV22`, `pMarinePIDV22`, and the IvP helm. The viewer shows the vehicle's horizontal path over the `forrest19.tif` background and its simulated depth in meters.

## Run the demo

From this mission directory, with the MOOS-IvP binaries on your PATH and a graphical session available, run `./launch.sh 5`. Juliet uses the local MOOSDB port 9000. On Windows, run it from the project's Ubuntu/WSLg shell. Omit `5` for real time.

1. Click **DEPLOY**. Juliet starts at the surface, navigates to the loiter, and dives toward 50 m. Watch **Dep(m)** or the depth beside Juliet's name.
2. At about 50 m, click **GTDEPTH-true**. Juliet targets 40 m for 60 simulation seconds, then 30 m and 20 m for 45 seconds each. Each hold starts when Juliet reaches that target. The three-depth sequence runs three times, then Juliet resumes its 50 m loiter. **GTDEPTH-false** switches back to the loiter depth early.
3. Click **RETURN**. Juliet heads to the start at `(0,0)` with a 50 m depth target until the return waypoint completes. Press `q` in the launcher terminal to end the simulation.

To compare the helm's setpoint, the simulated depth, and the profile's capture events in a second terminal, run:

```sh
uXMS juliet.moos DESIRED_DEPTH NAV_DEPTH GTD_DEPTH_ACHIEVED IVPHELM_ALLSTOP
```

`juliet.moos` configures the apps and viewer controls. `juliet.bhv` defines the loiter, depth profile, and return waypoint. The `JULIET_*` log directory contains the recorded MOOS variables.
