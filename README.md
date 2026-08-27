# transcribe-cpp-builds

Prebuilt [transcribe.cpp](https://github.com/handy-computer/transcribe.cpp) CLI
(`transcribe-cli`) binaries, pinned per release and fetched by Obey Voice's
`obey-voice models ensure` when `stt_provider: transcribecpp`.

Upstream ships release tarballs containing only the shared libraries — the CLI
is a `cmake` `examples/` target — so consumers would otherwise have to build
from source. These tarballs close that gap.

transcribe.cpp is MIT-licensed; each tarball carries upstream's `LICENSE` and
`THIRD-PARTY-LICENSES.md` next to the binary. Nothing here is Obedience Corp
code. Model weights are licensed separately and are **not** distributed here.

## Releases

| Tag | Upstream | Platform | Asset |
|-----|----------|----------|-------|
| `transcribecpp-cli-v0.2.2` | v0.2.2 (`c6a9257`) | darwin/arm64 (Metal + CPU) | `transcribe-cli-0.2.2-darwin-arm64.tar.bz2` |

linux/amd64 is not built yet. On other platforms, build transcribe.cpp from
source and point `transcribecpp_binary` at the result.

## Build provenance

`transcribecpp-cli-v0.2.2`, darwin/arm64: upstream `v0.2.2` (`c6a9257`) built
with the repo's default cmake preset on macOS 15 / Apple M4 Max. The binary
links only system frameworks (Accelerate, Metal, MetalKit, Foundation,
CoreFoundation, libc++, libobjc) and embeds its ggml Metal library, so it runs
from a bare extraction with no companion dylibs.

Tarballs are `tar.bz2` to match the archive format Obey Voice's asset installer
extracts.
