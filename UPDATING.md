# Moving to another Paper build

The patch is specific to [26.4.1 ALPHA build 74](https://fill.papermc.io/v3/projects/paper/versions/26.4.1/builds/74). Start with an unmodified candidate from [PaperMC](https://papermc.io/downloads/paper). Check [issue 14561](https://github.com/PaperMC/Paper/issues/14561), the actual source change and the commits included in the downloadable build. A higher build number alone does not establish a fix.

## Compare the official build

1. **Keep a restore point.** Stop the test instance cleanly. Save the worlds, player data, generator configuration and matching plugin storage together. Restore into an isolated copy and verify it opens. Keep the original snapshot offline.
2. **Check fresh worlds first.** Use the new official build with exactly the generator versions and settings you plan to use. Check new chunks on both sides of the origin and in every enabled dimension. Verify plots, roads and walls, voids, oceans, floors, ceilings and the grid or caves your game modes require.
3. **Check saved and neighboring terrain.** Make an independent copy of a world created with the patched build. Record completed chunks, edge chunks, marker blocks and container contents. Open the copy on the official candidate. Verify existing data and then request both adjacent and distant untouched chunks. A neighbor can already have terrain even if nobody visited it.
4. **Save, stop and reopen.** Check the same samples again. Watch for height errors, seams, missing inventories, generation exceptions and save failures. [Paper's update guide](https://docs.papermc.io/paper/updating/) covers general backup and update practice.

If the stock candidate passes, prefer it and retire the patch for that version. Our [test report](TEST-REPORT.md) covers a return to the original build 74. It makes no prediction about how a later build will read or extend the terrain.

If anything is wrong, stop the test. Save the affected copy for diagnosis and restore the whole matching snapshot into a separate directory. Do not delete region files or try to undo generation by swapping JARs. Never open a world from a newer data version on an older server.

## If you enabled either world guard

Treat the [optional rules](WORLD-GUARDS.md) as a separate decision. A fix for #14561 can restore generator callbacks while still allowing vanilla rocks and mineshafts. Official Paper has no implementation of these patch-specific flags. Remove them when comparing an official executable.

Compare the same seed and coordinates with the rules off and on in separate copies. Check the original bedrock and grid positions, previously generated starts and partially generated neighbors. A saved mineshaft reference can become active again after a switch. Check an unrelated structure and a second world using the same generator as controls.

Reconfirm the dimension keys and generator classes whenever a plugin changes. If an official build resolves the callback problem, retire the base patch. If a separate rule is still necessary, review it against the new decoration, structure search, start, reference and placement code before porting it. Neither published patch is validated on any other build.

## If an official build still fails

Keep the original patch and checkout intact. Start a separate branch from the new official source revision. Compare the upstream changes in the terrain builder, custom generator, chunk data, heightmaps and worker scheduling with the [review](REVIEW.md). Check the API and data version, including any new upgrade paths.

Port only the changes still needed. Follow [Paper's source patch workflow](https://github.com/PaperMC/Paper/blob/main/CONTRIBUTING.md) to regenerate the affected paperweight patches from the new base. A clean Git apply is insufficient evidence of compatibility. Do not carry over the old build label, source tree hash or checksum.

Run the regression tests and the full clean build. Repeat the fresh-world and saved-world comparisons above. Record the new commit, patch digest, generated binary digest and observed outcomes separately. If a custom generator fails or terrain cannot be verified, keep that build out of production.
