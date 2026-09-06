# MHI2 AU37x CarPlay patches

Documentation for [chefranov/mhi2-au37x-carplay](https://github.com/chefranov/mhi2-au37x-carplay) — CarPlay maneuvers and album art on
the Virtual Cockpit, and the MMI touchpad as a D-pad, for Audi MHI2 head units on the
`MHI2_ER_AU37x` train.

The [README](https://github.com/chefranov/mhi2-au37x-carplay#readme) is the short version: what the patches do and the two install
commands. These pages are the detail.

* **[Compatibility](Compatibility)** — which builds this fits, what can go wrong on a
  build it does not fit, the checks to run on the unit first, the cluster coding cover
  art needs, and which navigation apps route guidance can show.
* **[Installation](Installation)** — both install routes in full, a manual route that
  needs no scripts, Windows line endings, everything the installer changes, upgrading
  and uninstalling.
* **[Verifying and troubleshooting](Troubleshooting)** — reading the log to see whether
  it worked, every symptom reported so far and its cause, and Recovery if the HMI does
  not come up.

Three patches live here, and each can be installed or left out on its own:
**route guidance** (CarPlay maneuvers in the cluster), **cover art**, and the
**touchpad D-pad**.
