# aicgui

A bloat-free, improved immediate-mode GUI library written natively in **aic** (zero-CRT Win64).

Inspired by [Dear ImGui](https://github.com/ocornut/imgui), rebuilt from first principles for `aic` with explicit ownership, a zero-allocation steady-state frame loop, modern single-row utility widgets, and a zero-dependency native Win32/GDI32 ClearType backend.

## Why aicgui?

- **Zero bloat:** ~57 KB standalone Win64 GUI `.exe` (`examples/demo.aic`), zero CRT, zero external C/C++ libraries, zero bundled font-packing blobs (`stb_truetype` / `stb_rect_pack`).
- **Backend-agnostic DrawList:** Widgets emit contiguous POD `DrawCmd` primitives with an interned `textData` arena (`aicgui/draw.aic`). `Clear()` resets lengths while retaining capacity — zero heap allocations per frame in steady state.
- **Explicit ownership:** No hidden global state soup — all UI state lives in `GuiContext` passed by `&c`.
- **Improved modern ergonomics:**
  - Compact single-line rows (`32px`) with built-in multi-column splits (`BeginColumns` / `NextColumn` / `EndColumns`) and `SameLine()`.
  - Inline filled-bar sliders (`SliderF32`, `SliderI32`), crisp pill toggles (`Toggle`), `Checkbox`, `Selectable`, `TabPill`, `ProgressBar`, `Button`, `AccentButton`, `SectionHeader`, and `Separator`.
  - Built-in calm Dark (`DefaultDarkStyle`) and Light (`DefaultLightStyle`) themes with single-accent discipline.
- **Native Windows rendering:** `aicgui/win32_gdi.aic` renders into an offscreen 32-bit BGRA DIB surface with rounded-rect SDF coverage, clip-rect stacking, native `Segoe UI` ClearType text, Win11 dark title bar + rounded corners (`dwmapi`), and single-`BitBlt` flicker-free presentation.
- **100% `aic gate` verified:** Every module passes formatting, strict typechecking, readability/nesting rules, and embedded native unit tests.

## Architecture

| Module | Purpose |
|---|---|
| `aicgui/types.aic` | `Vec2`, `RectF`, packed `0xAARRGGBB` color helpers, clamping, FNV-1a `HashId` |
| `aicgui/style.aic` | `Style` palette & layout metrics (`DefaultDarkStyle`, `DefaultLightStyle`) |
| `aicgui/draw.aic` | Backend-agnostic `DrawList` command buffer + contiguous text arena |
| `aicgui/ctx.aic` | `GuiContext`, `InputState` bitflags, `LayoutState`, panels, columns, ID stack |
| `aicgui/widgets.aic` | Immediate-mode widgets (`Toggle`, `Checkbox`, `SliderF32`, `SliderI32`, `Button`, `AccentButton`, `ProgressBar`, `Selectable`, `TabPill`, `Label`, `Separator`) |
| `aicgui/win32_gdi.aic` | Native Win32 window + input pump + offscreen 32-bit BGRA/ClearType renderer |
| `examples/demo.aic` | Interactive native Win64 demo app with live Dark/Light theme switching |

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

## Minimal Example

```aic
module app needs(Ffi);

import std::time;
import std::win::user32;
import aicgui::types;
import aicgui::ctx;
import aicgui::widgets;
import aicgui::win32_gdi;

export i32 main() needs(Ffi)
{
    u8* hwnd = win32_gdi::CreateAppWindow("aicgui", 640, 420);
    if (hwnd == (u8*)0) return 1;
    defer user32::Destroy(hwnd);

    Surface surf = win32_gdi::CreateSurface(640, 420);
    defer win32_gdi::FreeSurface(&surf);

    GuiContext c = ctx::NewContext();
    defer c.Free();

    bool vsync = true;
    f32 scale = 100.0;
    InputState inp = ctx::EmptyInput(640.0, 420.0);

    while (win32_gdi::PumpInput(hwnd, &inp, 0.016))
    {
        if (inp.viewportW > 0.0 && inp.viewportH > 0.0)
        {
            win32_gdi::ResizeSurface(&surf, (i32)inp.viewportW, (i32)inp.viewportH);
            c.BeginFrame(inp);
            bool _open = c.BeginPanel("Settings", types::MakeRect(16.0, 16.0, inp.viewportW - 32.0, inp.viewportH - 32.0));
            bool _v = widgets::Toggle(&c, "VSync", &vsync);
            bool _s = widgets::SliderF32(&c, "Render Scale", &scale, 50.0, 200.0);
            c.EndPanel();
            c.EndFrame();
            win32_gdi::RenderDrawList(&surf, c.draw);
            win32_gdi::Present(&surf, hwnd);
        }
        time::SleepMs(16);
    }
    return 0;
}
```
