# Current state of the live system (2026-11-28)

This is what the repo ships and what the machine actually runs. Upstream
`b00t0x/WhateverXe` does **not** carry the Tiger Lake fixes listed below.

## Boot arguments actually used

```
-allow3d -disablegfxfirmware -igfxdvmt -wex-noccs
```

- `-disablegfxfirmware` is **mandatory** on this board (Intel Iris Xe 0x9A49).
  Removing it kills acceleration entirely (tested 2026-11-26: no Metal, wrong colours).
- `-wex-noccs` exists **only** in the jkbuha fork (below), not in upstream.

## Driver actually used

`WhateverXe.kext` from `github.com/jkbuha/WhateverXe`, branch `xps-unified`
(sha256 `b4dc48b499e48440…`, 2 072 048 bytes, reports version 0.8.5).

Upstream `b00t0x/WhateverXe` has **none** of the Tiger Lake fixes this machine
depends on. Verified against upstream `main` source:

| symbol | upstream | jkbuha fork |
|---|---|---|
| `tglHangWake` / `-wex-tgl-no-hangwake` | 0 | 17 |
| `TGLRC6Live` (RC6 forensics) | 0 | 3 |
| `orphanstamp` | 0 | 2 |
| `poshfix` | 0 | 2 |
| `-wex-noccs` | 0 | present |

Upstream 0.8.6 added an eDP display-sleep timeout fix, but has **no** forcewake,
GT-frequency, POSH or `-wex-noccs` work. Do **not** replace the fork with
upstream on this machine without re-testing everything.

## Measured effect of the fork (same machine, same workload)

| metric | upstream 0.8.5 | jkbuha fork |
|---|---|---|
| `WindowServer` during YouTube | 94 % | 31–37 % |
| `MTLCompilerService` | 65–90 % | 0 % |
| GPU resets per hour | 18 | 2 |

## Known unsolved issues on this machine

1. **Phantom GPU reset** — `Signature 801`, all engines report **idle**, yet the
   driver resets. Matches `kern_tgl_reset_trace.hpp`: *"RCS idles with head==tail
   while newer work stays queued until the next hang check resets again"*.
   After this, the desktop stays sluggish until reboot.
2. **Real render hang** — `Signature 813`, RCS+BCS `busy - in a batch buffer`.
   `-wex-noccs` targets this one ("Dual Context - Invalidate hang").
3. **Display sleep** — upstream 0.8.6 claims a fix; not yet available in the fork.
4. **Internal microphone** — not exposed by VoodooHDA on this codec (ALC256).
   Only the combo-jack mic appears. Accepted limitation.
5. **Audio hot-plug** — layout 21 works cleanly but requires boot with the plug
   inserted. Accepted limitation.

## Diagnostics available from the fork

```
ioreg -l -w0 | grep -oE '"TGLRC6Live" = <[0-9a-f ]+>'
ioreg -l -w0 | grep -oE '"TGLCSBResetSnap" = <[0-9a-f ]+>'
ioreg -l -w0 | grep -oE '"WhateverXeNoCCS" = <[0-9a-f ]+>'
```

`WhateverXeNoCCS` returns `{occurrences, patched}`. `{1, 1}` means the
`-wex-noccs` rename applied. `TGLCSBResetSnap` is all zeroes until a reset happens.
