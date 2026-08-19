# epoca-apps

First-party guest applications for the [Epoca](https://github.com/replghost/epoca) programmable workbench.

These are sandboxed PolkaVM programs that run inside Epoca browser tabs.

## Apps

| App | Description | API |
|-----|-------------|-----|
| `counter` | ViewTree counter demo | ViewTree (declarative UI) |
| `framebuffer-test` | Bouncing rectangle framebuffer test | Framebuffer (pixel buffer) |
| `moonpool` | Moonpool game | Framebuffer (pixel buffer) |
| `quake` | GPL Quake engine for PVM; game data supplied through content slots | Framebuffer v1 |
| `librequake` | LibreQuake 0.09-beta Lite PAK content for the Quake engine | Content |

## Building

Each app builds independently. You need the PolkaVM cross-compilation toolchain:

```bash
cd counter
cargo +nightly build -Z build-std=core,alloc \
  --target $(polkatool get-target-json-path --bitness 32) \
  --release
polkatool link target/riscv32-polkavm-fixed/release/counter-guest -o counter.polkavm
```

## Packaging as .prod

Bundle the compiled `.polkavm` binary with a `manifest.json` into a ZIP:

```bash
cp counter.polkavm bundle/app.polkavm
cd bundle && zip -r ../counter.prod manifest.json app.polkavm assets/
```

Open in Epoca via File > Open or drag-and-drop.

## License

MIT - see [LICENSE](LICENSE).

Quake and LibreQuake retain their upstream licenses; their product directories
include the corresponding license and provenance files.

These apps are SDK examples. Use them as starting points for your own Epoca guest programs.
