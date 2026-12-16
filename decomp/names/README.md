# Function names for 50 Cent: Blood on the Sand (Xbox 360)

Names for functions in the retail executable, for reading crash reports and lining up a disassembly or a port.

**Executable:** `default.xex`, USA/Europe disc, SHA-256 `5c6eb301ba2f272e5d26d3cab22b675494d0bee1807f433816a272b99e476892`.
Image base `0x82000000`. Addresses are virtual addresses in that image, so they apply directly to a recompilation of the same executable.
Check the hash before relying on the addresses; another build of the game will not line up.

| File | What it is |
|---|---|
| `functions.csv` | One row per named function: `address`, `size` (bytes), `name` (readable), `symbol` (as linked, C++ names mangled), `source`, `library`, `confidence`, `matched`, `evidence` |
| `ghidra_symbols.txt` | The same names for Ghidra's `ImportSymbolsScript.py` (`<symbol> <address> f`) |

## Where the names come from

- **`xdk`**: the function is proven to be an Xbox 360 SDK library function (graphics, audio, C runtime, networking and so on), compared against the SDK library itself. The name is that function's own symbol. Confidence `high`.
- **`string`**: a game function named from the game's own assert or log text, e.g. a function that prints `TriangleMesh::loadPMap: pmap creation failed!` is named `TriangleMesh::loadPMap`. Confidence as given; `low` means the string points at the function but has not been confirmed another way.

Functions without a proven name are left out rather than guessed. `matched` says whether the function's code has been matched byte-for-byte in our decompilation yet; the name does not depend on it.

These names are provided for interoperability and preservation only (see `../LICENSE`). They contain no game code or data.
