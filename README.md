# Paper 26.4.1 world generation patch

An unofficial source patch for **Paper 26.4.1 ALPHA build 74**. It restores custom terrain generation for server owners investigating [Paper issue 14561](https://github.com/PaperMC/Paper/issues/14561). Use it for isolated testing while evaluating upstream builds.

> [!NOTE]
> **Start new disposable tests with stock Paper.** [Paper 26.4.1 ALPHA build 79](https://fill.papermc.io/v3/projects/paper/versions/26.4.1/builds/79) was the first official build to include [Paper PR #14623](https://github.com/PaperMC/Paper/pull/14623), which restores custom terrain generation callbacks. Keep the build 74 patch as a historical test artifact. The [optional world guards](WORLD-GUARDS.md) address separate issues and should be evaluated independently. Neither the upstream fix nor these patches repair chunks that have already generated. See [the comparison guide](UPDATING.md) before testing.

> [!WARNING]
> **Use disposable worlds only.** An unpatched build can load existing plots and islands correctly, then generate ordinary terrain in adjacent chunks. Switching back to a patched JAR leaves those chunks in place. Starting the server can generate terrain before anyone joins.

## Choose a build

| Test goal | Apply |
| --- | --- |
| Missing terrain callbacks, such as hills across plot roads or land filling an island void | [Base patch](paper-26.4.1-74-worldgen.patch) only |
| A CaveBlock roof pierced by forest rocks or SkyGrid blocks displaced by mineshafts | Base patch, then [optional world guards](paper-26.4.1-74-world-guards.patch) |

The base patch restores the plugin's decisions for noise, surface and caves separately, including generators that keep some vanilla stages. It is unchanged from [revision 1](https://github.com/mrfdev/paper-26.4.1-worldgen-patch/tree/26.4.1-74-r1).

**Revision 2** adds two independent rules for later decoration and structure placement. Both default to off. Each matches one exact dimension key and generator class. [Find your targets and enable a rule](WORLD-GUARDS.md) without editing a plugin. Neither patch repairs existing terrain.

## Results at a glance

The patch passed checks on 98 PlotSquared chunks and 60 custom BentoBox samples. With both rules enabled, all 1,280 checked roof cells were bedrock and all 2,352 checked grid positions were occupied. [See the controls and limitations](TEST-REPORT.md#revision-2).

## Build and verify

- [Build and install](BUILD.md) · Verify checksums and source trees, then compile Paperclip from the pinned Paper sources.
- [Test report](TEST-REPORT.md#revision-2) · Compare fresh chunks, controls, restarts and swaps to official Paper.
- [Code review](REVIEW.md) · Read the safeguards, limits and regression test command.
- [Moving to another Paper build](UPDATING.md) · Check for an official fix and reassess the two optional rules independently.

The patches include Java regression tests. This repository distributes source and documentation only. No plugin files, server binaries, worlds or runtime configurations are included.

## Provenance

- [Official build 74 metadata](https://fill.papermc.io/v3/projects/paper/versions/26.4.1/builds/74) · [Paper source at the tested commit](https://github.com/PaperMC/Paper/tree/9f4248b5f745d796695a1c04c4c5d49776d890e3) · [Patch checksums](SHA256SUMS)
- Independent work by mrfdev, developed, reviewed and tested with OpenAI Codex. The review describes automated checks and AI-assisted analysis. PaperMC has not endorsed this project.
- Published 19 December 2026 under the [GNU GPL v3](LICENSE.md). Upstream copyright and license notices remain in effect. See [Paper's licensing notes](https://github.com/PaperMC/Paper/blob/9f4248b5f745d796695a1c04c4c5d49776d890e3/LICENSE.md) and the [MIT notice](licenses/MIT.md).
