# Paper 26.4.1 world generation patch

An unofficial source patch for **Paper 26.4.1 ALPHA build 74**. It restores custom terrain generation for server owners investigating [Paper issue 14561](https://github.com/PaperMC/Paper/issues/14561). Use it for isolated testing while evaluating upstream builds.

> [!WARNING]
> **Use disposable worlds only.** An unpatched build can load existing plots and islands correctly, then generate ordinary terrain in adjacent chunks. Switching back to a patched JAR leaves those chunks in place. Starting the server can generate terrain before anyone joins.

## What this changes

On the affected path, Paper passes the plugin generator into Minecraft's terrain builder but skips its callbacks for normal chunks. That can put hills across a plot road or fill a sky island's void with land. The patch restores the plugin's decisions for noise, surface and caves separately, including generators that keep some vanilla stages.

The [engine patch](paper-26.4.1-74-worldgen.patch) includes Java regression tests. You build Paperclip from the pinned Paper sources. No compiled software, worlds or runtime configurations are distributed here.

| Start here | What you'll find |
| --- | --- |
| [Build and install](BUILD.md) | Verify the patch, compile Paper and run a test in isolation |
| [Test report](TEST-REPORT.md) | Fresh terrain, saved chunks, build swaps and exceptions |
| [Code review](REVIEW.md) | Failure cases, safeguards and remaining limitations |
| [Moving to another Paper build](UPDATING.md) | Check an official fix or port the patch to a different base |

## Results at a glance

The final comparison checked 98 PlotSquared chunks and 60 custom BentoBox samples across six game modes, plus 12 controls. All passed on the patched build. In a separate run, structures and vines triggered three strict terrain checks. The [report](TEST-REPORT.md#additional-observations) explains what the replays showed.

**Check fresh terrain even when existing builds look fine.** The patch does not repair previously generated chunks. It changes no region file format and makes no guarantee about other builds, generator settings or data packs.

## Provenance

- [Official build 74 metadata](https://fill.papermc.io/v3/projects/paper/versions/26.4.1/builds/74) · [Paper source at the tested commit](https://github.com/PaperMC/Paper/tree/9f4248b5f745d796695a1c04c4c5d49776d890e3) · [Patch checksum](SHA256SUMS)
- Independent work by mrfdev, developed, reviewed and tested with OpenAI Codex. The review describes automated checks and AI-assisted analysis. This is not an official PaperMC release or endorsement.
- Published 19 December 2026 under the [GNU GPL v3](LICENSE.md). Upstream copyright and license notices remain in effect. See [Paper's licensing notes](https://github.com/PaperMC/Paper/blob/9f4248b5f745d796695a1c04c4c5d49776d890e3/LICENSE.md) and the [MIT notice](licenses/MIT.md).
