# STOP — unverified Gerber

Do **not** order a PCB from `TransistorTester-1.49-UNVERIFIED-Gerber.zip`.

The archive was generated from the retrieved EasyEDA PCB only to preserve the current project state. EasyEDA reported:

- 16 incomplete connections;
- 12 other clearance/DRC violations;
- 28 total DRC errors.

See `../../docs/HARDWARE.md` for the affected nets and violation categories.

The hardware author confirms that the visible EasyEDA PCB image/PDF is correct and was used to manufacture and solder the working board. The warning here applies specifically to this automatically generated Gerber package and its unresolved EDA connectivity/DRC state, not to the proven manual copper artwork.

A production release requires:

1. correcting all incomplete nets;
2. correcting or consciously reviewing every clearance violation;
3. rerunning DRC with zero unexplained errors;
4. verifying board outlines, layer polarity, drill files, and all three PCB blocks;
5. regenerating Gerbers and checking them in an independent Gerber viewer.

Current archive SHA-256:

```text
3b7f01514cdf8b2481271ae7ce3ed8eac5c782eae6c7720bf2cf36e948adb820
```
