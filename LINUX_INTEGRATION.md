# Linux integration branch notes

Branch: `linux-integration` (push target: [Obsidian-Jackal/xenia](https://github.com/Obsidian-Jackal/xenia))

Commits made on this fork use **Obsidian Jackal** `<enkouyami@gmail.com>` with GPG key `4624A3BF04ED806F`. Merged upstream PR commits retain their original authors; only the merge commits / local integration commits are authored+signed here.

Working tree: this `xenia` checkout (sibling worktrees listed below).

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
- `#2018` SysV ABI via `GetNativeParam` (merge conflict in `hir/value.cc`:
  kept the PR’s `u64` cast for unsigned `MulHi`)

Local build fix:

- `third_party/cxxopts` bumped to upstream **v2.2.1** (`302302b`) on this
  branch (replaces the temporary v2.1.1 `max()+1` vendor patch). Checked
  builds under Clang 18 `-Werror` with no `-Winteger-overflow`; keeps
  `cxxopts::OptionException`. Trial branch: `exp/cxxopts-2.2.1`.

Local runtime fixes (Bayonetta demo bring-up, Checked):

- `emulator.cc` `CompleteLaunch`: marshal to UI thread via
  `CallInUIThreadSynchronous` when CLI launch runs on the emulator thread
  (canary behavior; Checked asserted `IsInUIThread()` and aborted).
- `threading_posix.cc` `PosixCondition<Thread>` dtor: disable
  `pthread_cancel`/`pthread_join` (canary FIXME). `XThread::Exit` can
  `ReleaseHandle()` before `Thread::Exit`, so the dtor ran on the dying
  thread and aborted with `terminate called without an active exception`.
- `shader_translator.cc` `GatherVertexFetchInformation`: allow Xenos
  vfetch stride `0` (documented `[0, 255]`); Checked `assert_not_zero`
  aborted mid-intro. Bindings keyed from the parsed full-fetch constant
  so `vfetch_mini` does not use non-authoritative mini const bits.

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

Bayonetta demo (title `53458828`, Xbox Live STFS Game Demo):

- Source ISO was MagicISO-wrapped Live content, **not** an XGD/XISO disc.
  Extract the `LIVE` package and launch **extensionless** (`.iso` goes through
  `DiscImageDevice` and fails with `kErrorFileMismatch` / `-30`):

```bash
mkdir -p /tmp/bayonetta-demo
isoinfo -J -i path/to/bayonetta.iso \
  -x '/Content/0000000000000000/53458828/00080000/05BB9C86B39E127AE053EAD9B0B03FFAB66B675E53' \
  > /tmp/bayonetta-demo/bayonetta_demo
export PATH="/usr/lib/llvm-18/bin:$HOME/.local/bin:$PATH"
# Prefer discrete GPU (this machine: 0=Intel, 1=NVIDIA, 2=llvmpipe)
./build/bin/Linux/Checked/xenia --vulkan_device=1 /tmp/bayonetta-demo/bayonetta_demo
```

- Progress after local runtime fixes: past SEGA logo and Bayonetta intro video;
  sustained `VdSwap` / pipeline creation for multi-minute runs (timeout-killed,
  not abort). Prefer `--vulkan_device=1` (NVIDIA) over Intel for playable pace.

### Rebuild

DNS on this host’s stub resolver is broken; use:

```bash
echo -e 'nameserver 8.8.8.8\nnameserver 1.1.1.1' > /tmp/resolv.conf.xenia
export PATH="/usr/lib/llvm-18/bin:$HOME/.local/bin:$PATH"
# from the xenia repo root:
bwrap --dev-bind / / --ro-bind /tmp/resolv.conf.xenia /etc/resolv.conf bash -lc './xb setup'
./xb build --config=checked -j"$(nproc)"   # or whatever config xb maps to checked_linux
```

`llvm-ar` must be on `PATH` (`/usr/lib/llvm-18/bin`).

### PPC instruction tests

`xb gentests` needs `third_party/binutils/bin/powerpc-none-elf-as` (not present yet).
Until gentests works, use a real XEX for guest execution validation.

## Next steps toward playable native Linux

1. Keep exercising Bayonetta demo (and other titles) for the next Checked abort /
   guest hang past the intro; log + coredump as before.
2. Rebase/port Vulkan resolution scaling (`#2315`) and finish `#2329` review locally if needed.
3. Build `powerpc-none-elf` binutils and run `xb gentests` + `xenia-cpu-ppc-tests`.
4. Consider packaging only after games boot past the title screen / into gameplay.
