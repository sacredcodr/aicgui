# aicgui Engineering & Anti-Slop Standards

A concrete guide to **what good code is vs. what slop is** in `aicgui` (and `aic` systems programming in general). Every rule below comes from a real bug, benchmark, compiler proof, or review catch encountered while building this repository.

---

## 1. Data Shape & Ownership First

### Good
- **Explicit ownership:** All UI state lives in `GuiContext` passed by `&c`. Backend resources live in `Surface` or `D3D11Renderer` with paired `Init`/`Free` functions.
- **Packed value types & flat arenas:** Colors are packed `u32` (`0xAARRGGBB`, native Win32 DIB byte order). `DrawList` stores contiguous POD `DrawCmd` structs and interns strings into a single `u8* textData` arena (`u32 textOffset; u32 textLen;`). `Clear()` resets lengths to `0` while keeping heap capacity — **zero per-frame allocations in steady state**.
- **Explicit bitflags over parallel booleans:** `InputState.buttons` (`kBtnLeftDown | kBtnLeftPressed | ...`) and `LayoutState.flags` (`kLayoutInPanel | kLayoutSameLine`) satisfy `aic`'s `E0903` rule and prevent impossible boolean combinations.

### Bad (Slop)
```aic
// BAD: 5 parallel booleans (triggers E0903, impossible states like down=false && pressed=true)
struct InputState
{
    bool mouseDown;
    bool mousePressed;
    bool mouseReleased;
    bool rightDown;
    bool rightPressed;
};

// BAD: Per-frame heap allocation or storing borrowed `str` views in DrawCmd (E0302/E0303)
```

---

## 2. Measure First, Optimize the Real Limiter

Never guess a speedup by reading code. Freeze a calibrated benchmark, record baseline `p50`/`min`/`max`, name the limiter, fix it, and re-measure.

**Real `aicgui` case study (860x540 full demo frame, 5 rounds x 20 frames, `--opt=2`):**
- **Baseline:** `38,465 us/frame` (38.5 ms CPU) + `SleepMs(16)` (~31 ms Windows timer quantization) = **~14 FPS**.
- **Named limiter:** Per-pixel `PutPixel` + float SDF + integer `/ 255` on ~1.2M interior/border pixels per frame, plus unconditional `SleepMs(16)`.
- **Fix:**
  1. **Do not do unused work:** Border strokes (`DrawStrokeRoundedRectPx`) never touch interior pixels (140x fewer pixels). Rounded rect interiors use flat spans; only the 4 small `rad x rad` corners run analytic AA SDF.
  2. **Do it cheaper:** 8-byte aligned 64-bit (`u64`) opaque span fills (2 pixels/store) and division-free shift alpha blending: `(t + 128 + ((t + 128) >> 8)) >> 8`.
  3. **Do not poll:** Replace `SleepMs(16)` + `GetAsyncKeyState` with Win32 `WaitMessage()` (**0% idle CPU**, instant wakeup on input/paint).
- **Verified result:** `1,379 us/frame` (**1.38 ms/frame**, **27.9x faster**, ~700 FPS CPU-capable).

### Bad (Slop)
```aic
// BAD: Calls PutPixel + BlendColor (/ 255) on every interior pixel of a 624x508 panel
for (y in y0..<y1)
{
    for (x in x0..<x1)
    {
        if (InsideRoundedRect(x, y, r, rad))
        {
            PutPixel(&s, x, y, color);
        }
    }
}

// BAD: Unconditional SleepMs(16) caps responsiveness to ~30 Hz and burns CPU at idle
while (PumpInput(hwnd, &inp, 0.016))
{
    RenderFrame();
    time::SleepMs(16);
}
```

---

## 3. Win32 & DirectX 11 Lifecycle Discipline

### Good
- **Attach `defer` immediately after acquiring a resource** (never after a fallible second step that could early-return and leak the first handle).
- **Idempotent init & clean partial-failure teardown:** `InitRenderer` calls `FreeRenderer` on any failure path; `AicGui_Init` calls `AicGui_Shutdown` before allocating and on any partial failure.
- **Zero-initialize Win32/DX11 structs** (`mem::Zero((u8*)&bd, sizeof(BlendDesc))`) so unused fields (`rt1..rt7`) are never stack garbage.
- **Save and restore host D3D11 pipeline state** (`SaveD3D11State` / `RestoreD3D11State`) in DLL/overlay renderers so host 3D pipelines are never clobbered.
- **Preserve Z-order on GPU:** Batch contiguous runs of SDFs and glyphs in submission order (`UploadBatches` + `RecordBatch`), never "all geometry then all text" (which draws background text over foreground popups/windows).
- **Handle real Win32 lifecycle edge cases:**
  - `WM_ERASEBKGND` returns `1` (no white resize flash).
  - `SetCapture` on `WM_LBUTTONDOWN`, `ReleaseCapture` on `WM_LBUTTONUP`, reset `g_btnDown = 0` on `WM_CAPTURECHANGED` / `WM_CANCELMODE`.
  - `TrackMouseEvent(TME_LEAVE)` + `WM_MOUSELEAVE` clears hover when the cursor leaves the window.
  - `WM_SIZE` / `WM_PAINT` live-repaint callback updates viewport size **without** consuming queued edge inputs (`g_btnPressed`, `g_keysPressed`, `g_charCount`, `g_wheelTicks`).

### Bad (Slop)
- Returning early between `CreateRgbaSurface` and `defer FreeObject(bmp)` (leaks GDI handle).
- Calling `SnapshotInput()` inside `WM_PAINT`, silently eating a click or keypress before the main loop sees it.
- Drawing all geometry in pass 1 and all text in pass 2, letting background labels bleed through foreground popups.
- Arming a `KeyBind` and reading `lastVkPressed` in the same frame so clicking arms and immediately binds the click.

---

## 4. `aic` Compiler & Prover Craft

Always run the full compiler toolchain loop:
```powershell
aic fmt <file.aic> --write
aic check <file.aic>
aic why-check <file.aic>
aic gate <file.aic>
aic judge <file.aic>
```

### Rules That Keep `aic` Fast and Clean
1. **Short, flat functions:** <= 45 lines (`E0901`, target <= 25), <= 2–3 nesting depth (`E0902`), Allman braces, early-return guards.
2. **Prove away runtime checks:** Run `aic why-check` and eliminate surviving overflow/bounds traps with `@overflow(wrap)` on intentional wrapping/index arithmetic or `requires(...)` / explicit bounds guards (`if (i < arr.len)`).
3. **Avoid nested-struct-by-value calls on `&self` (`aic` v0.2 quirk):** Read scalar fields (`self.input.mouseX`, `self.layout.panelRect.x`) or pass pointers (`DrawList*`) instead of passing a nested struct field (`self.input`, `self.layout.panelRect`) directly as a by-value struct argument.
4. **No duplicate global type names across modules:** Name GUI float rects `RectF` so importing `std::win::user32` (which exports Win32 integer `Rect`) never triggers `E0214`.
5. **No UTF-8 BOM:** Never write `.aic` files with PowerShell 5.1 `Set-Content -Encoding UTF8` (BOM bytes trigger `E0001`).

---

## 5. UI/UX Restraint (Zero Visual Slop)

- **Calm surfaces:** Deep neutral obsidian canvas (`#0E0F12`), subtle surface step for panels (`#15171C`), crisp 1px hairline borders (`rgba(255,255,255,0.08)`). No heavy box-inside-box borders or outer shadow halos.
- **Single-accent discipline:** Reserve the accent color strictly for active/ON state (active tab, ON toggle track, slider fill, focused input border, primary CTA). Inactive controls stay muted slate so ON vs. OFF scans instantaneously.
- **Compact single-line rows (`32px`):** Label left, control right. Inline filled-bar sliders instead of tall 2-line sliders.
- **One signal per meaning:** No decorative dots next to titles, no filler tags/breadcrumbs, no helper subtitles when the label and control affordance are already self-evident.

---

## 6. Verification Checklist (Before Any Commit)

1. `aic fmt --write` on every touched `.aic` file.
2. `aic gate` passes on **every** `.aic` file in `aicgui/` and `examples/` (not just the file you edited).
3. Tests exercise **real state transitions** (press + release clicks, slider drag, `KeyBind` arm -> bind -> Escape clear, scroll height invariance when `scrollY > 0`, WARP D3D11 shader compilation + GPU `DrawInstanced`, DLL `Init -> SetMouse -> Shutdown`).
4. Both shipping binaries build cleanly (`--opt=2`): `aicgui_demo.exe` (`--subsystem=windows`) and `aicgui_menu.dll` (`--dll`).
5. Run a fresh-context Two-Axis Review (Axis 1: Spec & edge-case interactions; Axis 2: Lifecycle safety, simplicity & smells), fix all real defects, and re-run `aic gate` before pushing.
