# Optional rules for CaveBlock and SkyGrid

Use these rules only if a fresh-world comparison shows the problem. The [base patch](paper-26.4.1-74-worldgen.patch) addresses [Paper #14561](https://github.com/PaperMC/Paper/issues/14561). A generator can run correctly and still allow vanilla decoration or structures to change its output later. The [second patch](paper-26.4.1-74-world-guards.patch) lets you test two narrowly scoped changes to those later stages.

**Both rules start off.** Each accepts one exact dimension key and generator class. No installation, plugin or world name is built in. There are no wildcard or list selectors.

| Symptom | JVM property | Effect in the matching dimension |
| --- | --- | --- |
| Mossy cobblestone replaces part of a CaveBlock roof | `worldgenPatch.protectBedrock` | A mossy cobblestone blob skips existing bedrock at any height. It can still form on other blocks. |
| A mineshaft cuts through a SkyGrid lattice | `worldgenPatch.skipMineshafts` | Suppresses ordinary and mesa mineshaft starts, new references, placement from saved references and normal structure searches. Other structures can still generate. |

## Identify a target

1. [Build with the optional patch](BUILD.md#add-the-optional-world-guards). Use an isolated, throwaway installation with the intended generators. Even a discovery run can generate chunks.
2. Run `java -DworldgenPatch.logGenerators=true -jar paper.jar --nogui`. Load the relevant worlds. Look for `Worldgen guards for` in the console.
3. Copy the full `namespace:path@fully.qualified.ClassName` from that line, without the surrounding spaces or the parenthesized settings. Check the namespace and case. A display name, folder name or plugin name can differ. The Nether and End have their own keys.
4. Stop the instance. Use a new disposable world set for the comparison, or restore a snapshot made before the test coordinates were generated. Keep the same keys, seeds, generators and settings.

## Enable only the rule you need

The example below uses **fictional targets**. Replace each quoted target with the value from your own log and remove any unused line. Put each `-D` option before `-jar`. Single quotes in Bash preserve a `$` in a nested class name.

```bash
java \
  '-DworldgenPatch.protectBedrock=example:roof_demo@org.example.CaveGenerator' \
  '-DworldgenPatch.skipMineshafts=example:grid_demo@org.example.GridGenerator' \
  -jar paper.jar --nogui
```

Every matching generator logs its decisions even without the discovery option. For the example above, expect these lines with your actual targets.

```text
Worldgen guards for example:roof_demo@org.example.CaveGenerator (protectBedrock=true, skipMineshafts=false)
Worldgen guards for example:grid_demo@org.example.GridGenerator (protectBedrock=false, skipMineshafts=true)
```

If a line is missing, stop and check the generator registration, class name, dimension key and JAR. A typo, renamed class, wrapper or wrong namespace leaves the rule off. Repeating a property replaces the earlier value. Recheck the lines after every update.

## Check the result

- Use two fresh copies of the same starting data. Keep the rules off in the control. Compare the same coordinates with the intended rule enabled. Check a second dimension using the same generator as a control.
- For a roof, inspect an area where a forest rock actually crossed bedrock in the control. Check every roof cell and look for mossy cobblestone away from the bedrock.
- For a grid, inspect both kinds of mineshaft at known starts. Check grid positions, neighboring chunks and a different structure that should still appear. A successful startup or an empty search result alone is insufficient.
- Save, stop and reopen. Compare completed chunks and newly finished neighbors separately. See the [measured results](TEST-REPORT.md#revision-2) and [implementation limits](REVIEW.md#optional-world-guards).

To turn a rule off, remove its property and restart. **No setting undoes generation.** Existing holes, finished structures and saved references remain. A different build can use those references when finishing neighboring chunks. Keep a complete offline snapshot and follow the [switch-back procedure](UPDATING.md).
