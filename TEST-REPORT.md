# Terrain test report

## Revision 2

**19 December 2026 · Minecraft Java 26.4.1 · Paper ALPHA build 74**

The [base patch](paper-26.4.1-74-worldgen.patch) is unchanged. The [optional patch](paper-26.4.1-74-world-guards.patch) adds two independent rules. Forest rocks and mineshaft pieces can overwrite terrain after the generator callbacks run correctly. These cases are separate from [#14561](https://github.com/PaperMC/Paper/issues/14561).

Both patches applied in order to a clean checkout of [the pinned Paper commit](https://github.com/PaperMC/Paper/tree/9f4248b5f745d796695a1c04c4c5d49776d890e3). The resulting source tree was `c280d0f1421cc145b6ee04b65237e39d51c145e0`. A clean Gradle check passed **10,981 tests**, including 31 in `ChunkDataTest` and `CustomTerrainTest`, with 24 skipped and no failures or errors. Paper excludes its slow suite from the standard task. The [review](REVIEW.md#regression-tests) gives the working suite selection command.

The final comparison covered 45 starts and clean shutdowns across the general checks, the targeting tests and the fixed-material repeat.

### How to reproduce the comparison

Use the [target guide](WORLD-GUARDS.md) and the [game mode versions](#bentobox) below. All examples here are synthetic test cases. The coordinates are **chunk X and Z**, including the minus signs. Confirm the seed of each dimension separately. A fixed primary world seed alone does not ensure the game modes use it.

1. Make fresh copies with seed `99876` and vanilla structures and decoration available. Set CaveBlock depth to 256, enable its roof and use windswept hills as the default biome. Check the roof at Y=255. Use a SkyGrid with four-block spacing. Keep the generator and dimension key identical across the runs.
2. Check the entire roof at `(-349, 256)`, `(-285, 304)`, `(-269, 304)`, `(-365, 320)` and `(-381, 336)`. Compare the number of bedrock cells against 1,280. Check for remaining mossy cobblestone outside the bedrock.
3. Check ordinary mineshafts at `(309, -279)` and `(-155, -237)` and a mesa mineshaft at `(-1403, -1510)`. Check 784 expected grid positions in each chunk, at four-block intervals from Y=−64 through Y=128. Count air at expected positions and inspect structure starts and references separately.
4. Save, stop and compare persisted terrain. Use separate fresh starts for the control and each rule. If the control does not reproduce the collision, find an affected sample before judging the rule.

### Rules tested separately and together

Each row used fresh copies of the same three dimensions. We checked the registered generator, the prior chunk status and the live material fingerprint against the saved data. The last column used the server's structure search API at a known start of each mineshaft variant.

| Active options | Roof cells replaced out of 1,280 | Empty grid positions out of 2,352 | Ordinary and mesa shafts found |
| --- | ---: | ---: | --- |
| None | 62 | 35 | Both |
| Generator logging only | 62 | 35 | Both |
| Wrong class for the roof and wrong namespace for the grid | 62 | 35 | Both |
| Bedrock protection only | 0 | 33 | Both |
| Mineshaft exclusion only | 62 | 0 | Neither |
| Both rules | 0 | 0 | Neither |

All eight vanilla control chunks kept identical block-state fingerprints across all six runs. Where bedrock protection was active, forest rock still appeared away from the bedrock. With mineshaft exclusion active, the grid samples contained no mineshaft starts or references. The empty-cell metric counts air, so we checked structure metadata separately.

The weighted grid varied between 33 and 35 empty positions with mineshafts allowed. To isolate the effect of the roof rule, we repeated the four on/off combinations using only obsidian for grid blocks. With mineshafts allowed, both runs had 35 empty positions. With mineshafts excluded, both kept 2,352 of 2,352 obsidian positions. Toggling only the roof rule left all eight SkyGrid chunk fingerprints, structure starts and reference origins identical in each pair.

All 24 completed chunks from the run with both rules kept their block-state fingerprints through a switch to official build 74 and back. **This establishes readback only.** It does not show that official build 74 will generate the surrounding terrain correctly.

### Scope and saved neighbors

Changing the world key or swapping the generator classes left the rules inactive. In a separate mixed run, the selected SkyGrid still generated a trial chamber at `(306, -286)` with its start, reference and more than 300 tuff bricks. The CaveBlock comparison world in that run still showed the forest rock collision. A separate restart reproduced all 24 saved samples.

Five partially generated SkyGrid neighbors finished with all 3,920 checked grid positions occupied. Three chunks already carried mineshaft references. Their recorded source positions stayed intact and the guard prevented placement during completion. Two previously finished chunks retained their existing block states, starts and reference origins. This test never removed a stored mineshaft.

### Base behavior with the optional patch installed

With both rules off, the issue reporter's example again produced 1,024 correct columns. All 16 callback combinations and positions passed, as did 18 vanilla comparisons. Each legacy test generator handled 425 callbacks with no replay, stale heights, shared random streams or wrong blocks.

PlotSquared had zero incorrect block positions across 98 chunks. All six BentoBox modes passed the 60 custom samples and 12 controls. Official Paper preserved the 72 saved BentoBox samples, then failed all 20 new custom samples in the same comparison. The four fresh controls passed. A separate switch from the patch to official Paper and back preserved all seven custom overworlds and the contents of their test containers. Fresh generation at an unpatched plot boundary still failed.

Network isolation produced update and authentication lookup errors. Fresh installations reported missing blueprint bundles and configuration versions. The logs also showed converter fallback notices and world statistics timeouts. No unexpected chunk generation or save exceptions appeared.

These are isolated, sampled results for build 74. They do not establish production safety or compatibility with other builds. The [revision 1 method](#method) and [limitations](REVIEW.md#remaining-limitations) still apply. The test probes, dependencies and runtime files are outside this repository.

## Revision 1

**19 December 2026 · Minecraft Java 26.4.1 · Paper ALPHA build 74**

These earlier results cover the base patch alone. The [source patch](paper-26.4.1-74-worldgen.patch) restored the expected terrain in the final comparison. **Unmodified build 74 could read completed terrain and still generate incorrect chunks beside it.** A separate run also showed why checking a single seed can be misleading.

### Method

The control was [official build 74](https://fill.papermc.io/v3/projects/paper/versions/26.4.1/builds/74). The candidate used the same base with this engine patch. Both ran against newly generated worlds. The tests compared untouched coordinates, saved and stopped cleanly, then reopened the data. A successful startup alone did not count as a pass.

The final run completed 24 starts and shutdowns. Each start checked the executable and extracted runtime. Both builds reported Minecraft 26.4.1, protocol 779 and world data version 5141. The checks compared in-memory samples with independently decoded region files, including block states and surface heights. The integration probes and third-party software are outside this repository. The [Java regression tests](REVIEW.md#regression-tests) are part of the patch. The comparison used the same engine changes as the published patch.

| Check | Official 74 | Patched 74 |
| --- | --- | --- |
| [Issue reporter's example](https://github.com/Hex27/WorldgenTutorialPlugin/releases/tag/26.4), four chunks | 0 of 1,024 correct columns | 1,024 of 1,024, with no unexpected liquids |
| Eight combinations of noise, surface and caves at two coordinates | 0 of 16, no callbacks | 16 of 16 with the expected stage order and edits |
| Ordinary terrain vs a generator delegating all stages | 18 of 18 matched within the run | 18 of 18 matched, also matching the official fingerprints in the final run |
| PlotSquared 7.6.1 and WorldEdit 7.4.7 build 7755 | 2,202,358 incorrect block positions | Zero incorrect positions across 98 chunks |
| BentoBox 3.26.1 build 442, six modes | 58 of 60 custom samples failed | 60 of 60 custom samples passed |
| Legacy generator under two workers | Zero legacy callbacks | 425 calls for each generator, with no duplicate calls, stale heights, random stream errors or wrong blocks |

The serial generator reached one simultaneous call. The parallel-capable generator reached two. The automated build recorded 10,970 passing tests, 24 skipped and no errors or failures. These counts exclude a slow map color check that Paper omits from its standard test task.

### PlotSquared

Two 7 × 7 chunk areas covered positive and negative coordinates. The probe checked 9,633,792 block positions. Each 103 × 103 block plot period contained 9,216 grass blocks, 1,005 quartz blocks and 388 wall tops at the expected heights. The unmodified build produced ordinary terrain, with no expected quartz roads or wall tops.

All 98 saved chunk fingerprints matched through a patched restart, an official restart on a copy and a return to the patch. Two builds spanning chunk boundaries retained their barrels, named items, lore, quantities and persistent item data.

### BentoBox

The default and controlled profiles covered 17 and seven world instances respectively, each sampled at three fresh coordinates. Each comparison began with separate copies of the same initialized seeds. Level 2.33.0 was present.

| Game mode | Correct fresh samples on the patch | What was checked |
| --- | ---: | --- |
| AcidIsland 2.2.0 build 1150 | 12 / 12 | Water level, floor, bedrock, Nether ceiling and floorless ocean |
| AOneBlock 1.30.0 build 602 | 6 / 6 | Empty overworld. Vanilla Nether and End counted as controls |
| BSkyBlock 1.21.0 | 12 / 12 | Void, Nether ceiling, End and a water-only profile |
| CaveBlock 1.24.0 build 542 | 12 / 12 | Filled terrain, high cavities, floor and roof with selective vanilla stages |
| ChunkBlock 1.6.0 build 67 | 6 / 6 | Void overworld. Secondary dimensions disabled by default |
| SkyGrid 2.3.0 | 12 / 12 | Weighted grid in every enabled dimension and a controlled obsidian grid |

The 12 vanilla controls passed on both builds. All 72 original samples kept their saved states on the official readback. A subsequent request for new chunks on that official build failed 19 of 20 custom samples, **including all 12 custom overworld samples**. An empty vanilla End chunk can happen to match an expected void.

### Why rollback needs a backup

A separate run replaced only the executable in one disposable installation, going from patched to official and back. The plot world and all six game mode overworlds kept their identifiers, seeds, generators, existing terrain and test containers. Fresh generation was a different matter.

In one line of PlotSquared chunks, the patched build had already prepared terrain through chunk 74. The official build generated wrong terrain from 75 through 88, including neighbors beyond the last requested chunk. On returning to the patch, correct generation resumed at 89. **These numbers describe one observation, not a safe buffer distance.** Already generated neighbors remained wrong.

### Independent build from the published patch

A clean checkout of the pinned Paper commit accepted the engine patch on its own. The resulting Git tree was `448be8b4df53122383549290bb8b57ee8d88401b`. The five modified engine classes were byte-for-byte identical to the ones in the original comparison. The clean build passed the full automated check, including all 20 tests across `ChunkDataTest` and `CustomTerrainTest`.

Five additional starts checked the rebuilt JAR. The original reproduction again went from 0 to 1,024 correct columns. The seven-world comparison again preserved the terrain, world identities and container contents through a patched, official and patched restart sequence.

### Additional observations

- A separate sample with different seeds passed 69 of 72 strict BentoBox checks. A bastion crossed the AcidIsland Nether water surface and a fortress crossed the SkyGrid Nether lattice. Repeating those seeds in new worlds with structures off restored all 256 water cells and all 528 grid positions. This diagnostic did not change the patch or the default generator settings.
- The third sample contained all 784 expected obsidian anchors plus two vines. Repeating the seed reproduced the same saved block states. All 72 samples from that run, including these three, retained their saved states when reopened on official 74.
- One earlier ordinary-terrain comparison differed at 26 block positions and six height readings. Both variants were reproduced on unmodified Paper by changing the overlap of neighboring requests. Only oak leaves and leaf litter differed. The final run kept the original comparison rules.
- Isolated runs produced update and authentication lookup failures, fresh-install blueprint messages, a deprecation warning in a PlotSquared dependency and one statistics timeout. No unexpected chunk system or save errors appeared in the final run.

These tests sampled terrain and persistence. They did not cover real player activity, full historical world conversion, sustained load, crash recovery, every structure interaction or a later official fix. Repeat the [installation checks](BUILD.md#4-install-and-test) with your own generators and the [upgrade comparison](UPDATING.md) before trusting a different build.
