# AGENTS.md — SWTORWrapper

Instructions for anyone (human or agent) maintaining this repo. User-facing docs are in
[README.md](README.md); the DLL it injects is
[SWTORFix](https://git.jedi95.com/jedi95/SWTORFix) (and its `AGENTS.md` covers the patch
itself).

## What this is

A .NET Framework 4.8 WinForms tray app that starts the SWTOR launcher, waits for the game
client to appear, and injects `SWTORFix.dll` into it with `CreateRemoteThread` +
`LoadLibraryA`. Two processes are supported: `swtor.exe` (DX9) and `swtor_RC2.exe` (DX12).

It has exactly two jobs:

1. **Get the DLL into the client**, whichever executable the launcher picks.
2. **Get out of the way.** It is not a launcher replacement, not a patcher, not a
   persistence mechanism, and it stores nothing about the user except an opt-in cached
   login command line.

## Invariants

1. **Resolve every path from the executable's directory, never the working directory.**
   The ini, the cache file and `SWTORFix.dll` all go through `ExeDirectory()`. A shortcut,
   Steam or a launcher with its own "Start in" must not change what gets loaded.
2. **Parse the ini in managed code.** `GetPrivateProfileIntA` is ANSI-only, so a UTF-16 ini
   — what PowerShell's `Out-File` writes by default — reads as "key absent" and silently
   returns the fallback. `ReadIniValue` handles UTF-8, UTF-16 with BOM, CRLF and LF.
3. **The cache is off by default and is a live credential when on.** `CacheHours=0` means
   the cache file is neither read nor written. When on, `swtor_cmdline_cache.txt` holds the
   client command line including the login token; it is git-ignored, must never be logged,
   and must never be committed or attached to a release. Deleting it forces a fresh login.
4. **Never replace `launcher.exe`.** The SWTOR launcher self-updates and Steam's "verify
   integrity" restores it, so the replacement does not survive a patch. Steam users get
   watch mode; that is the supported path.
5. **Fail loudly.** Every stage that can fail (open, allocate, write, create thread, cache
   read/write, WMI lookup) reports through `OutputDebugString` with the target image and
   pid. A wrapper that fails silently is worse than one that refuses.
6. **Watch mode tracks PIDs correctly**: remember injected pids, drop exited ones (so a
   reused pid is injected again), and never re-inject a live one every tick.
7. **Publish binaries from Gitea only.** Attaching them to GitHub got the account suspended
   once — DLL injection trips the malware scanner regardless of intent. GitHub releases are
   source-only and say so.
8. **No persistence beyond what the user sets up.** Watch mode is meant to be started from
   a `shell:startup` shortcut the user creates. Do not add a service, scheduled task or
   registry run key.

## Flow

```
Main(args)
├─ -watch / --watch / /watch ............ RunWatcher()          (tray, inject on sight)
└─ otherwise
   ├─ -ignorecache / --ignorecache / /ignorecache ... force the launcher for this run
   ├─ GetCacheHours()        [launcher] CacheHours, 0..48, default 0
   ├─ GetProcessNames()      [launcher] ProcessNames, default "swtor,swtor_RC2"
   ├─ cache usable?          file exists, fresh, CacheHours > 0
   ├─ start                  cached command line  OR  launcher.exe
   ├─ WaitToInject()         poll every 200 ms; inject each match; exit after injection
   │                         or 10 s after the launcher exits
   │                         (launcher path only, cache on: capture the client command
   │                          line via WMI Win32_Process and rewrite the cache)
   └─ InjectDLL()            OpenProcess → LoadLibraryA address → VirtualAllocEx →
                             WriteProcessMemory(path) → CreateRemoteThread
```

`SWTORFix.dll` must sit beside `SWTORWrapper.exe`; that is the only file the wrapper loads.
The injected DLL reports its own install state through `OutputDebugString`, so DebugView
shows the wrapper's `injected …` line followed by the fix's `[SWTORFix] …` lines. That pair
is the end-to-end success signal.

## Build

Windows, Visual Studio 2022 or 2026, **.NET Framework 4.8**, platform **x64**. No NuGet
packages; references are BCL plus `System.Management` for the WMI command-line lookup.

```
msbuild SWTORWrapper.sln /p:Configuration=Release /p:Platform=x64 /m /v:m
```

Output: `SWTORWrapper/bin/x64/Release/SWTORWrapper.exe`. Ship the `.pdb` too.

The project still carries `Debug|x86` and `Release|x86` groups from the original template.
They are not used; the client is x64 and `OpenProcess` must match. Do not "fix" the x86
configurations, and do not switch the product to AnyCPU — `PlatformTarget` must stay x64 so
the process is 64-bit even on a 64-bit-only client.

## Test

There is no automated test harness: this is process-injection and tray UI, and the honest
test is a real launch. Run this matrix before a release.

| case | how | expected |
|---|---|---|
| normal launch | `SWTORWrapper.exe`, log in | wrapper exits after injecting; `[SWTORFix]` install lines follow the `injected` line |
| cached launch | `CacheHours=1`, launch twice | second run skips `launcher.exe`, goes straight to the client; cache file rewritten only on the launcher path |
| cache bypass | `-ignorecache` with a valid cache | launcher appears; cache untouched for that run |
| bad cache | corrupt/delete `swtor_cmdline_cache.txt` | falls back to the launcher, logs the decision, does not crash |
| watch mode | `SWTORWrapper.exe -watch`, start the game normally | tray icon appears; injects once per client pid; `Exit` closes it |
| DX12 client | force `swtor_RC2.exe` (or let the launcher pick it) | injects into RC2; `[SWTORFix]` prints the RC2 stamp and scan-installed RVAs |
| wrong dir | shortcut with a different "Start in" | ini, cache and DLL are still resolved from the exe directory |

DebugView is the only diagnostic surface — there are no log files, by design. Check that
the resolved ini path and the parsed values appear; that line is what turns "my setting did
nothing" into a one-look answer.

## Adding a client executable name

A future patch may rename the client again. No rebuild is needed: add the name to
`[launcher] ProcessNames` in `SWTORWrapper.ini` (`swtor,swtor_RC2,swtor_new`). `.exe` is
optional, case does not matter, and an empty or missing key falls back to
`DefaultProcessNames` in `Program.cs`. Only change the default when a rename is confirmed
for everyone, and keep the old names until the old client is gone.

## Releasing

Version is a plain counter (`1.0`, `1.1`, `1.2`), independent of the game version and of
SWTORFix's tags. The release body must state which SWTORFix release is required, because the
DX12 client needs a DLL that supports it, and older DLLs do not.

On Gitea (`git.jedi95.com/jedi95/SWTORWrapper`), attach `SWTORWrapper.zip` containing:

```
SWTORWrapper.exe
SWTORWrapper.pdb
SWTORWrapper.ini     the commented example
```

GitHub gets source only, with the release body linking to the Gitea asset and explaining
that binaries are not hosted there. Historical note: Gitea's packaged `1.0` was built from a
later commit (it already contains watch mode and lacks DX12 support), which is why `1.2` is
the first release with a matching source tag. Do not "correct" that history; just do not
repeat it — tag the commit you actually built from.

## Known limitations

- **The DLL path is written as ANSI** (`Encoding.Default`, `LoadLibraryA`). A game installed
  under a path containing characters outside the system code page will get a mangled path
  and fail to load, with the wrapper reporting a successful thread creation. If a user
  reports "injected but no `[SWTORFix]` lines", check the install path first. The fix is
  small (allocate `Encoding.Default.GetBytes(dllName + '\0').Length` bytes and pass
  `LoadLibraryW` instead); it is not applied here because it has never been observed and
  changing the injection path is not free.
- `launcher.exe` is started **by name** with `UseShellExecute = true`, so it resolves through
  the shell's search order (the wrapper's working directory first), not from `ExeDirectory()`.
  Running the wrapper from the game folder — what the README tells users to do — works. A
  shortcut with a different "Start in" can fail to find `launcher.exe` even though the ini,
  cache and DLL are still resolved correctly. If that is reported, the fix is
  `FileName = Path.Combine(ExeDirectory(), "launcher.exe")`, keeping `UseShellExecute = true`.
- Anti-virus will flag the injector. That is expected; the answer is documentation (source
  public, behaviour described) and Gitea hosting, not packing or obfuscation — obfuscation
  would make the detection worse and the project less defensible.
- The cache captures the command line from whichever client the launcher started, so it
  replays into the same executable. If the user switches DX9↔DX12 in the launcher, delete
  the cache.

## Handoff

- **Source**: `git.jedi95.com/jedi95/SWTORWrapper` (Gitea, public) and
  `github.com/jedi95/SWTORWrapper` (mirror, public). Binaries: Gitea release assets only.
- **Companion**: SWTORFix — the DLL, its gates and its jobs. The wrapper has no knowledge of
  what the DLL does; keep that separation.
- **Continuity risk**: release zips live only on the self-hosted Gitea instance. A successor
  should take over the host or re-publish the zips somewhere they control.
- **What must be transferred**: Gitea owner access (or the instance) and GitHub repo
  ownership. There are no secrets in this repo and no credentials to rotate.
- **Private variant**: `SWTORWrapperPrivate` on the same Gitea instance is the original
  private tree. It has been byte-identical to the public tree since the credential cache was
  restored for the public release — diff them before assuming it holds anything extra.
