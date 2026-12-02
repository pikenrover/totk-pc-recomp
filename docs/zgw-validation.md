# ZGW compatibility validation

The fork is based on upstream commit `889da4e742729f9d810d0e6cafd20884b11e566b` (0.5.1).
Testing used independently supplied TotK 1.2.1 and ZGW 1.0.7, including its bundled UltraCam Calamity
3.5.0 BETA TEST, on Linux x86-64-v3. No game/mod files or generated test artifacts are included here.
The [README build guide](../README.md#compile-with-zgw-on-linux) describes the local build pipeline.

## Observed behavior

- Both plugins complete their constructor service runs twice and are accepted: 82 UltraCam hooks and 102 ZGW hooks.
- ZGW's RomFS overlay loads; a copied gameplay save loads and renders in Gerudo Shelter.
- Ordinary character movement and camera controls work.
- UltraCam freecam accepts translation, elevation and rotation. ZL + Down exits it, restores the HUD and returns
  ordinary controls. Two enter/exit cycles were exercised in one 18-world-second run.
- Test runs use a separate profile. The original save files were verified unchanged.
- The runtime library also compiles in full from this fork's source; verification is not limited to overlaying
  changed objects onto the upstream setup's prebuilt runtime archive.

## Frame-rate configuration

The bundled UltraCam `Main.ini` enables its own dynamic FPS control, forced frame lock and delta-time cap with
`MaxFPS = 30.00`. On the tested Linux installation, gameplay remained at 30 fps despite the recomp's `fps60` and
`realtime` patches being enabled and changes to its frame-rate limit. Changing only UltraCam's maximum to 60
produced 60 fps, confirming the separate limiter.

Keep `DynamicFPS = True` and set `AlwaysForceFrameLock = False` and `CapDeltaTimeToFPS = False` under `[FPS]`
in `profile/sdcard/UltraCam/TOTK/Config/Main.ini`. UltraCam replaces the game's VFR time-step function; disabling
its dynamic timing does not restore the recomp's time step. With `MaxFPS = 30.00`, the replacement then supplies
1/30 second per frame even at 60 fps, doubling simulation speed.

The generator also discarded internal site and code patches in the copies reached through a plugin's
original-function trampoline. UltraCam writes dynamic time into the VFR object, NOPs the original's internal
store, then calls the original; discarding that NOP let the original overwrite the dynamic time. Keeping dynamic
timing enabled alone therefore did not fix the old executable. `Emitter.unpatched_copy` now bypasses the entry
hook while retaining internal site patches and emitting separate original-function code variants. The VFR NOP
and UltraCam's internal timing load in another hooked function survive the original call.

The initial configuration-only validation incorrectly treated the runtime's game-time/wall-time ratio near 1.000
as proof of normal simulation speed. That ratio measures the recomp's own patch page; UltraCam's replacement can
supply a different time step. Copied-profile tests reproduced faster movement on the old executable both with
dynamic timing disabled and with it restored while `MaxFPS` remained 30. With the generator fix and dynamic timing
enabled, the same four-second input sequence produced similar displacement at 30, 60 and 90 fps; the old 60 fps
build moved much farther. Parent-process memory reads also checked UltraCam's dynamic seconds field (approximately
1/30, 1/60 and 1/90 respectively). All three corrected runs exited successfully. FPS and the runtime clock ratio
alone are insufficient to validate game speed when a plugin replaces timing functions.

The freecam failure was reproduced before the caller-preservation fix: after entering freecam, UltraCam filtered
its own controller reads as game reads, so subsequent movement and exit input never reached the native backend.
Its controller wrapper inspects the guest caller's return address. `rt_original` and the SDK hook forwarder now
preserve that address through nested import observers; actual host-to-guest calls retain their return sentinel.
The runtime selftest covers both behaviors.

## Checks

| Check | Result |
|---|---|
| Content guard and whitespace check | Passed |
| Plugin tests | 99 run; one platform skip, no failures |
| ExeFS patch tests | 14 passed |
| Runtime selftest, kernel probe | Passed, including nested import forwarding regression |
| NVN probe | 809 checks passed during the runtime repair |
| SIMD differential, x86-64-v3 | 2,000 encodings / 16,000 cases, zero failures |
| Instruction differential, x86-64-v3 | 3,000 encodings / 8,997 cases, zero failures |
| Atomic differential, x86-64-v3 | 198 tests / 3,168 cases, zero failures |
| SDK function differential, x86-64-v3 | 73 functions / 335 supported cases, zero failures |
| SIMD differential, x86-64-v2 | 2,000 encodings / 15,992 supported cases, zero failures |
| Instruction differential, x86-64-v2 | 3,000 encodings / 8,997 cases, zero failures |
| Atomic differential, x86-64-v2 | 198 tests / 3,168 cases, zero failures |
| SDK function differential, x86-64-v2 | 73 functions / 335 supported cases, zero failures |
| Flag helpers | 2,000,484 operand pairs each at O0 and O1, zero mismatches |

Sampling differential tests is not exhaustive instruction coverage. Unsupported Unicorn function states are
skipped by the existing harness. Passing v2 instruction tests does not establish that a v2 game build works.

## Known limitations and tests that do not pass

- `tests/excl_mt.py` fails its three ABA-detection cases on this Linux setup; its contention counters pass.
  Running the same test against the pristine upstream runtime headers reproduces the same failures. This fork
  does not modify those exclusive-monitor helpers or claim to fix that existing limitation.
- The lift-cache test that replaces a readonly file assumes Windows rename behavior and does not pass on POSIX,
  where a writable directory allows that replacement. The other 11 applicable cache tests passed during the repair.
- UltraCam raw keyboard/mouse/touch input and its optional network console remain unavailable. Controller input,
  including the recomp's keyboard-to-controller bindings, is the tested path.
- Linux shared aliases are required for this tested mod's hook installation. The existing copied-alias fallback
  remains on Windows; ZGW behavior there is unverified.
- No full playthrough, long-duration stability test, performance comparison, other game/mod version, Windows run,
  or complete GPU probe matrix is claimed. The upstream contribution checklist contains further requirements
  before proposing these changes for upstream integration.
