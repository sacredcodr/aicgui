# aicgui

A bloat-free, high-craft immediate-mode GUI framework written natively in **aic** (zero-CRT Win64).

Inspired by [Dear ImGui](https://github.com/ocornut/imgui), rebuilt from first principles for `aic` with explicit ownership, a zero-allocation steady-state frame loop, modern single-row utility widgets, sub-2ms CPU rendering with analytic anti-aliasing, and an event-driven native Win32/GDI32 ClearType backend.

## Highlights

- **Zero bloat:** ~90 KB standalone 4-page Win64 GUI `.exe` (`examples/demo.aic`), zero CRT, zero external C/C++ dependencies, zero bundled font-packing blobs (`stb_truetype` / `stb_rect_pack`).
- **Fast & crisp:** 8-byte aligned 64-bit span fills, division-free alpha blending, zero interior work on borders, and analytic anti-aliased rounded corners & circles (~1.69 ms/frame at 860x540, ~590 FPS CPU-capable).
- **Zero-lag Win32 event loop:** `WaitMessage()` idles at 0% CPU with instant wakeup on input/paint, live modal resize repainting via `SetPaintCallback`, `TrackMouseEvent(TME_LEAVE)` hover clearing, `SetCapture`/`ReleaseCapture` drag tracking, mouse wheel scrolling, and `WM_CHAR`/`WM_KEYDOWN` keyboard input.
- **Backend-agnostic DrawList:** Widgets emit contiguous POD `DrawCmd` entries + an interned UTF-8 text arena (`aicgui/draw.aic`). `Clear()` resets lengths while keeping capacity.
- **Explicit ownership:** All UI state lives in `GuiContext` passed by `&c`.
- **Extensive widget & layout suite:**
  - Layout: clipped panels (`BeginPanel`), wheel-scrollable panels with overlay scrollbar (`BeginScrollPanel`), `BeginColumns`/`NextColumn`/`EndColumns`, `SameLine`, `Indent`/`Unindent`, `Spacing`, ID stack (`PushId`/`PopId`), deferred overlay tooltips (`SetTooltip`).
  - Widgets: `Toggle`, `Checkbox`, `SliderF32`, `SliderI32`, `InputText`, `CycleSelector`, `CollapsingHeader`, `ColorRow`, `KeyValueRow`, `ProgressBar`, `Button`, `AccentButton`, `Selectable`, `TabPill`, `SectionHeader`, `Label`, `LabelMuted`, `Separator`.
  - Themes: `DefaultDarkStyle` and `DefaultLightStyle` with live accent switching and Win11 dark title bar (`dwmapi`).
- **100% `aic gate` verified:** Every module passes formatting, strict typechecking, readability/nesting rules, and embedded native unit tests.

## Architecture

| Module | Purpose |
|---|---|
| `aicgui/types.aic` | `Vec2`, `RectF`, packed `0xAARRGGBB` color helpers, clamping, FNV-1a `HashId` |
| `aicgui/style.aic` | `Style` palette & layout metrics (`DefaultDarkStyle`, `DefaultLightStyle`) |
| `aicgui/draw.aic` | Backend-agnostic `DrawList` command buffer + contiguous text arena |
| `aicgui/ctx.aic` | `GuiContext`, `InputState` (mouse/wheel/keyboard), `LayoutState`, scroll panels, columns, tooltips |
| `aicgui/widgets.aic` | Immediate-mode widget suite (`Toggle`, `SliderF32`/`I32`, `InputText`, `CycleSelector`, `CollapsingHeader`, `ColorRow`, `KeyValueRow`, `Button`, `TabPill`, `Selectable`, `ProgressBar`) |
| `aicgui/win32_gdi.aic` | Event-driven Win32 backend, live modal resize callback, `TrackMouseEvent`, 64-bit span AA rasterizer, ClearType `Segoe UI` text |
| `aicgui/d3d11_gpu.aic` | DirectX 11 GPU backend: 1-draw-call instanced HLSL SDF UI shader + Dual-Kawase frosted-blur HLSL shader, attaches to any `ID3D11Device` |
| `examples/demo.aic` | 4-page interactive native Win64 showcase (General, Display, Input & Scroll, Metrics) |
| `examples/menu_dll.aic` | Zero-CRT Win64 DX11 overlay/menu `.dll` (`AicGui_Init`, `AicGui_SetMouse`, `AicGui_Render`, `AicGui_Shutdown`) |

## Quick Start

### Run all tests & quality gates

```powershell
Get-ChildItem -Recurse aicgui,examples -Filter *.aic | ForEach-Object {
    aic gate $_.FullName
    if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }
}
```

### Build and run the native Win64 GUI demo

```powershell
aic build examples/demo.aic -o build/aicgui_demo.exe --subsystem=windows --opt=2
.\build\aicgui_demo.exe
```

### Build the zero-CRT Win64 DX11 menu `.dll`

```powershell
aic build examples/menu_dll.aic -o build/aicgui_menu.dll --dll --opt=2
```

## Engineering Standards

See [docs/CODING_STANDARDS.md](docs/CODING_STANDARDS.md) for the repository's concrete **Good vs. Slop** rules, `aic` prover workflow, Win32/D3D11 lifecycle invariants, and performance benchmark methodology.
