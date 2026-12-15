# Reconstruct the proposed source tree

Obtain the [upstream NVDA project](https://github.com/nvaccess/nvda) and verify the full commit below. Use a separate, clean, disposable clone. Leave submodules uninitialized and automation disabled. Verify SHA256SUMS.txt against a trusted copy of this packet. Never apply over personal work.

In a POSIX terminal, start in this contribution directory. Replace the example path with your clean local clone. These operations check the staged tree only and leave working files untouched. Use the disposable clone solely for this comparison.

```sh
set -eu
packet="$PWD"
shasum -a 256 -c SHA256SUMS.txt
cd /path/to/disposable/nvda
test "$(git rev-parse HEAD)" = fb1d37fb019a66e77ce9a6e86cb9b62c7793967f
test -z "$(git status --porcelain)"
git apply --cached --check "$packet/BEW-Accessibility.patch"
git apply --cached "$packet/BEW-Accessibility.patch"
test "$(git write-tree)" = "$(cat "$packet/TREE.txt")"
git diff --cached --stat
```

A verified tree describes file content, not author or build provenance. Inspect staged files with git show using an index path such as :bew/artwork.py. For a checked-out reconstruction use a second disposable clone and substitute --index for --cached on both git apply lines. Run the original Python artwork generator only after code review. Windows builds also need the pinned submodules, SDK, compiler, runtimes, localization inputs and toolchain. The patch does not supply them.
