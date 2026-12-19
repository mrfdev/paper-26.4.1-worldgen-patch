# Build and install on a disposable instance

This patch targets **Paper 26.4.1 ALPHA #74** at commit [`9f4248b5`](https://github.com/PaperMC/Paper/commit/9f4248b5f745d796695a1c04c4c5d49776d890e3). Use Git and a full JDK 25. Paper supplies the Gradle wrapper. A source ZIP lacks the Git metadata that Paper needs.

Use a new empty directory outside every server installation. The commands below run in one Bash session. Git needs a local commit identity. If you normally use Windows, use a Bash environment that preserves Unix line endings. The build downloads dependencies. Keep access to production files, services and credentials separate.

## 1. Verify the patch

```bash
set -eu
git clone --branch 26.4.1-74-r1 --depth 1 \
  https://github.com/mrfdev/paper-26.4.1-worldgen-patch.git worldgen-patch

patch_dir="$PWD/worldgen-patch"
(
  cd "$patch_dir"
  if command -v sha256sum >/dev/null; then
    sha256sum -c SHA256SUMS
  else
    shasum -a 256 -c SHA256SUMS
  fi
)
```

Expect `paper-26.4.1-74-worldgen.patch: OK`. Its SHA-256 is `a47168a10161fff53b16125fb88c57036f612ddd72b58e432238beaf33b1d2d0`.

## 2. Apply it to the exact Paper revision

```bash
base=9f4248b5f745d796695a1c04c4c5d49776d890e3
git clone --no-checkout https://github.com/PaperMC/Paper.git Paper-worldgen-74
cd Paper-worldgen-74
git remote set-url --push origin DISABLED
git switch -c codex/worldgen-74 "$base"
test "$(git rev-parse HEAD)" = "$base"
test -z "$(git status --porcelain)"

patch="$patch_dir/paper-26.4.1-74-worldgen.patch"
git apply --index --check --whitespace=nowarn "$patch"
git apply --index --whitespace=nowarn "$patch"
test "$(git write-tree)" = 448be8b4df53122383549290bb8b57ee8d88401b
git diff --cached --stat
```

Expect eight changed files. Inspect them with `git diff --cached`. The tree check compares every tracked file with the tested engine source. Stop if it fails. Two of the files are themselves paperweight patches, where a space marks a blank context line. Do not reformat the patch or use `--whitespace=fix`.

## 3. Compile and check

```bash
git commit -m "Apply world generation patch for Paper 26.4.1 build 74"
unset BUILD_NUMBER
export BUILD_STARTED_AT="$(date -u +%Y-%m-%dT%H:%M:%SZ)"
java -version
javac -version

./gradlew --no-configuration-cache -Porg.gradle.java.installations.auto-download=false applyPatches
./gradlew --no-configuration-cache -Porg.gradle.java.installations.auto-download=false \
  clean check :paper-server:createPaperclipJar

jar="$PWD/paper-server/build/libs/paper-paperclip-26.4.1-local.14561-SNAPSHOT.jar"
test -s "$jar"
printf '%s\n' "$jar"
```

Both Gradle runs must succeed. Use the resulting **Paperclip** JAR. The build reports a development version, and the commit and build time affect the binary checksum. Keep the local commit, the exact JAR and its SHA-256 together when comparing results. See [Paper's build guide](https://github.com/PaperMC/Paper/blob/9f4248b5f745d796695a1c04c4c5d49776d890e3/CONTRIBUTING.md) for the upstream workflow.

## 4. Install and test

1. Create a separate, access-restricted test installation. Give it its own working directory, ports and empty storage. Isolate all databases, queues and external integrations. Never attach production volumes, accounts or credentials.
2. With the test instance stopped, place the Paperclip JAR there as `paper.jar`. Put it at the root beside the startup command, **outside** the plugins directory. Keep an unmodified official JAR elsewhere for comparisons.
3. Before the first start, configure the intended generator for each custom world using the generator author's instructions. Use separate, newly created worlds for the first check. If a generator needs an initial setup run, let it do that in a throwaway world. Avoid generating the target world under the wrong generator.
4. Follow [Paper's setup guide](https://docs.papermc.io/paper/getting-started/) and review the Minecraft EULA. From the test directory run `java -jar paper.jar --nogui`. Confirm Minecraft 26.4.1, the development build identity and the expected generator registrations in the console. Stop if a generator fails to load.
5. Check **previously ungenerated** coordinates in every relevant dimension. Inspect plot interiors, edges and roads, island voids, oceans or floors as appropriate. Place a marker across a chunk boundary and put named items in a container. Run `save-all flush`, then `stop`. Wait for a clean shutdown. Restart and check the same samples and contents.
6. For a build comparison, follow the [switch-back procedure](UPDATING.md). Use a separate, disposable copy. A simple startup check cannot detect this regression.

If the shape is wrong, stop. Keep the failed test copy for diagnosis and start again from a known-good snapshot. **Replacing the executable cannot reverse terrain already written.**
