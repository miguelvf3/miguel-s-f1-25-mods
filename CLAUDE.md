# F2 Revamp (F1 25 addon for Swofty Launcher)

The addon is in `f2-feeder-career/`, id `miguelvf3.f2-revamp`. Read `f2-feeder-career/REVAMP.md` for design notes and past findings.

## Build and test

Run in Git Bash, from `f2-feeder-career/`. Both need zig on PATH:

```bash
export PATH="$(ls -d ~/AppData/Local/Microsoft/WinGet/Packages/zig.zig*/zig-*/ | head -1):$PATH"
SWOFTY_REPO=/c/Modding/SwoftyLauncher bash native/build.sh   # writes native/f2_feeder.dll (tracked)
bash native/test/run.sh                                      # off-game logic, ends with "all checks passed"
```

`db/career.json`, `lang/career.json` and `native/src/titles_2027.inc` are generated: edit `tools/gen.py` and run it, never the files.

## Rules

- Install only with the game closed: `tasklist | grep F1_25` must print nothing. All launcher profiles share the addons folder.
- Never overwrite the installed `miguelvf3.f2-revamp` folder for tests. Use the test copy, `miguelvf3.f2-revamp-dev`, in the `test` profile. Leave the `default` profile alone.
- Avoid big Frida scans and hooks. Prefer log probes in the DLL or static disassembly.
- Native code uses the launcher's bindings only: no custom hooks or offsets.
- Ask before deleting or changing saves, and keep backups.
- Keep `compat.platforms` as `["steam"]`: the EA app is untested.
- Before pointing at another addon, check both its id and its track code. They can differ: `pajko.portimao` has track `portimao26`.
- Commit or push only when asked, on `main`.
