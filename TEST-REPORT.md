# Terrain test report

**19 December 2026 · Minecraft Java 26.4.1 · Paper ALPHA build 74**

The [source patch](paper-26.4.1-74-worldgen.patch) restored the expected terrain in the final comparison. **Unmodified build 74 could read completed terrain and still generate incorrect chunks beside it.** A separate run also showed why checking a single seed can be misleading.

## Method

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

## PlotSquared

Two 7 × 7 chunk areas covered positive and negative coordinates. The probe checked 9,633,792 block positions. Each 103 × 103 block plot period contained 9,216 grass blocks, 1,005 quartz blocks and 388 wall tops at the expected heights. The unmodified build produced ordinary terrain, with no expected quartz roads or wall tops.

All 98 saved chunk fingerprints matched through a patched restart, an official restart on a copy and a return to the patch. Two builds spanning chunk boundaries retained their barrels, named items, lore, quantities and persistent item data.

## BentoBox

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

## Why rollback needs a backup

A separate run replaced only the executable in one disposable installation, going from patched to official and back. The plot world and all six game mode overworlds kept their identifiers, seeds, generators, existing terrain and test containers. Fresh generation was a different matter.

In one line of PlotSquared chunks, the patched build had already prepared terrain through chunk 74. The official build generated wrong terrain from 75 through 88, including neighbors beyond the last requested chunk. On returning to the patch, correct generation resumed at 89. **These numbers describe one observation, not a safe buffer distance.** Already generated neighbors remained wrong.

## Independent build from the published patch

A clean checkout of the pinned Paper commit accepted the engine patch on its own. The resulting Git tree was `448be8b4df53122383549290bb8b57ee8d88401b`. The five modified engine classes were byte-for-byte identical to the ones in the original comparison. The clean build passed the full automated check, including all 20 tests across `ChunkDataTest` and `CustomTerrainTest`.

Five additional starts checked the rebuilt JAR. The original reproduction again went from 0 to 1,024 correct columns. The seven-world comparison again preserved the terrain, world identities and container contents through a patched, official and patched restart sequence.

## Additional observations

- A separate sample with different seeds passed 69 of 72 strict BentoBox checks. A bastion crossed the AcidIsland Nether water surface and a fortress crossed the SkyGrid Nether lattice. Repeating those seeds in new worlds with structures off restored all 256 water cells and all 528 grid positions. This diagnostic did not change the patch or the default generator settings.
- The third sample contained all 784 expected obsidian anchors plus two vines. Repeating the seed reproduced the same saved block states. All 72 samples from that run, including these three, retained their saved states when reopened on official 74.
- One earlier ordinary-terrain comparison differed at 26 block positions and six height readings. Both variants were reproduced on unmodified Paper by changing the overlap of neighboring requests. Only oak leaves and leaf litter differed. The final run kept the original comparison rules.
- Isolated runs produced update and authentication lookup failures, fresh-install blueprint messages, a deprecation warning in a PlotSquared dependency and one statistics timeout. No unexpected chunk system or save errors appeared in the final run.

These tests sampled terrain and persistence. They did not cover real player activity, full historical world conversion, sustained load, crash recovery, every structure interaction or a later official fix. Repeat the [installation checks](BUILD.md#4-install-and-test) with your own generators and the [upgrade comparison](UPDATING.md) before trusting a different build.
