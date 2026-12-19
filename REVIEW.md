# Code review and limitations

Scope covers the eight files in the [engine patch](paper-26.4.1-74-worldgen.patch) against [Paper 26.4.1 build 74](https://github.com/PaperMC/Paper/tree/9f4248b5f745d796695a1c04c4c5d49776d890e3). This is an AI-assisted review backed by [test results](TEST-REPORT.md). It carries no upstream approval.

## Where the callbacks went missing

The affected [noise generator path](https://github.com/PaperMC/Paper/blob/9f4248b5f745d796695a1c04c4c5d49776d890e3/paper-server/patches/sources/net/minecraft/world/level/levelgen/NoiseBasedChunkGenerator.java.patch) receives a custom generator but runs the combined vanilla pass on ordinary chunks with a nonempty generation range. The [Bukkit contract](https://github.com/PaperMC/Paper/blob/9f4248b5f745d796695a1c04c4c5d49776d890e3/paper-api/src/main/java/org/bukkit/generator/ChunkGenerator.java) lets a plugin choose vanilla noise, surface and caves independently. A generator can keep the noise and still need to replace the surface or the caves.

The patch keeps the ordinary vanilla path intact. For custom terrain it runs each requested vanilla stage followed by the corresponding plugin edits on Paper's terrain executor. Surface rules read the columns left by the plugin. The existing bedrock callback remains in sequence. A generator supplying all its own terrain can skip the vanilla density buffer.

## Findings and safeguards

| Risk found during review | Change and check |
| --- | --- |
| A full-height plugin edit could overwrite an existing build during a below-zero upgrade. | Leave this special upgrade path to Paper. A regression test preserves an existing block at Y=62 and checks new bedrock at Y=−64. |
| A generator can query a height, replace a column or section and then see the old height. | Read the mutable generation maps or the requested height predicate. Invalidate stale maps after direct section writes. Check edits, emptied columns and saved heights. |
| Legacy callbacks can share random state across workers. | Give each chunk an independent seeded stream. Exercise serial and parallel-capable callbacks with two workers. |
| Treating every unsupported operation as a legacy opt-out can conceal a genuine generator failure. | Only a mixed-API generator's first legacy call can signal an opt-out. Require a direct, uncaused exception from the expected entry point. Propagate nested errors and later failures. |
| Blocking the legacy entry point for every mixed generator can break [PlotSquared's adapter](https://github.com/IntellectualSites/PlotSquared/blob/7.6.1/Bukkit/src/main/java/com/plotsquared/bukkit/generator/BukkitPlotGenerator.java#L286-L305). | Serialize that first decision. A real legacy implementation may return data. An explicit decline selects the staged API and logs the decision. |
| A generic development version string can confuse consumers inspecting the Minecraft version. | Use `26.4.1-local.14561-SNAPSHOT` for local builds. The executable retains a development identity. |

## Regression tests

The patch extends `ChunkDataTest` and adds `CustomTerrainTest`. After [applying the patch](BUILD.md), run these from the Paper source root for a focused check.

```bash
./gradlew --no-configuration-cache -Porg.gradle.java.installations.auto-download=false \
  :paper-server:test \
  --tests 'org.bukkit.craftbukkit.generator.ChunkDataTest' \
  --tests 'org.bukkit.craftbukkit.generator.CustomTerrainTest'
```

Run the full build and a real fresh-world comparison as well. A unit test cannot establish whether a third-party generator registers and runs correctly.

## Remaining limitations

- Bukkit exposes no explicit legacy capability flag. A genuine failure thrown directly in exactly the same form as an opt-out on the first mixed-API call is ambiguous. Check which path was selected for each generator.
- Material reconstruction uses vanilla stone, netherrack and end stone. Custom data packs with different base materials need separate checks. Exposed soil, fluids, ice, blending and carving boundaries deserve inspection.
- The patch leaves configured structures and decoration active. A valid structure can cross a void or grid. Examine the actual blocks if a shape check fails.
- The patch does not attempt to identify or regenerate earlier incorrect chunks. [Restoring a known-good snapshot](UPDATING.md) is the recovery path.
