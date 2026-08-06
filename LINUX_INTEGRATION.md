# Linux integration branch notes

Branch: `linux-integration` (local only; not pushed)

Working tree: `/media/obsidian_jackal/External_Organ/Downloads/git_projects/xenia`

Sibling experiment worktrees:

| Path | Branch | Purpose |
|------|--------|---------|
| `xenia` | `linux-integration` | Main combined stack |
| `xenia-sysv-2018` | `exp/sysv-2018` | Maintainer-preferred SysV (`#2018`) |
| `xenia-sysv-2228` | `exp/sysv-2228` | Alternate SysV thunk wrapper (`#2228`) |
| `xenia-linux-full` | `exp/linux-full` | Mirror of preferred full stack |
| `xenia-cxxopts-221` | `exp/cxxopts-2.2.1` | Trial bump cxxopts → v2.2.1 |

## Merged upstream PRs

General / correctness:

- `#2357` content deletion error handling
- `#2306` mspack OOB fix
- `#2076` BitStream overrun guard
- `#2325` per-game config leak fix

Linux / POSIX:

- `#2277` Linux vfs-tests link fix
- `#2229` filesystem_posix `GetInfo` size/name
- `#2230` memory_posix mmap fixes
- `#2337` use system premake when available
- `#2233` generic keyboard HID driver
- `#2234` GTK VirtualKey translation
- `#2018` SysV ABI via `GetNativeParam` (1 conflict resolved in `hir/value.cc`)

Local build fix:

- This branch bumps `third_party/cxxopts` to upstream **v2.2.1** (`302302b`).
  Checked `xenia-base` / `xenia-app` build under Clang 18 `-Werror` with no
  `-Winteger-overflow`; smoke launch OK (SDL/Vulkan). Keeps
  `cxxopts::OptionException`. Drops the v2.1.1 vendor `max()+1` patch from
  `linux-integration`.

## Intentionally not merged

- `#2228` — kept as alternate worktree; maintainer prefers `#2018`
- `#2326` — symptom-only mutex “restore”; rejected approach
- Stale Linux PRs (`#803`, `#1339`, `#1433`, `#1315`) — superseded / conflicting
- Vulkan `#2315` / `#2329` — next wave (rebase needed)

## Build result (this machine)

Binary:

```text
build/bin/Linux/Checked/xenia
```

~208 MiB ELF, linked with `config=checked_linux`.

Smoke launch (no game):

- Storage / content / cache roots under `~/.local/share/Xenia`
- SDL 2.30 init OK
- Vulkan instance OK (NVIDIA RTX 3050 Laptop, Intel RPL-P, llvmpipe)

### Rebuild

DNS on this host’s stub resolver is broken; use:

```bash
echo -e 'nameserver 8.8.8.8\nnameserver 1.1.1.1' > /tmp/resolv.conf.xenia
export PATH="/usr/lib/llvm-18/bin:$HOME/.local/bin:$PATH"
cd /media/obsidian_jackal/External_Organ/Downloads/git_projects/xenia
bwrap --dev-bind / / --ro-bind /tmp/resolv.conf.xenia /etc/resolv.conf bash -lc './xb setup'
./xb build --config=checked -j"$(nproc)"   # or whatever config xb maps to checked_linux
```

`llvm-ar` must be on `PATH` (`/usr/lib/llvm-18/bin`).

### PPC instruction tests

`xb gentests` needs `third_party/binutils/bin/powerpc-none-elf-as` (not present yet).
Until gentests works, use a real XEX for guest execution validation.

## Next steps toward playable native Linux

1. Load a known-good title XEX / ISO and capture crash logs (SysV path is in).
2. Rebase/port Vulkan resolution scaling (`#2315`) and finish `#2329` review locally if needed.
3. Build `powerpc-none-elf` binutils and run `xb gentests` + `xenia-cpu-ppc-tests`.
4. Consider packaging only after games boot past the title screen.
