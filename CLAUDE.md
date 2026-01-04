# CLAUDE.md - AI Assistant Guide for BeebEm-RG350

## Project Overview

BeebEm-RG350 is a **BBC Micro Model B emulator** ported to the RG350 handheld gaming device running Open Dingux. It is written in C/C++ using SDL for cross-platform graphics, input, and audio handling.

### Lineage
- Original BeebEm by David Alan Gilbert (1994)
- GP2X port (v0.6-1)
- RS-97 port (github.com/thefossilrecord/beebem-rs97)
- **This RG350 port**

### License
The source must be distributed with any binary distribution. See the license header in source files for full terms.

---

## Directory Structure

```
beebem-rg350/
├── *.cc, *.c, *.h      # Core emulator source (root level)
├── gui/                 # Custom "Economy GUI" widget library
│   ├── *.c, *.h        # Widget components (button, label, window, etc.)
│   ├── Makefile_*      # Platform-specific makefiles for GUI lib
│   └── libeg.a         # Built static library (generated)
├── dist/                # Distribution and packaging
│   ├── config/         # Keyboard mapping (.kbd) and ROM config files
│   ├── resources/      # BMP graphics, fonts, virtual keyboard
│   ├── make_opk.sh     # Script to create OPK package
│   ├── startup.cnf     # Startup configuration file
│   └── beebem.png      # Application icon
├── Makefile_RG350      # RG350 build (primary)
├── Makefile_OPEN2X     # Open2X/GP2X ARM build
├── Makefile_PC         # Desktop Linux build
├── Makefile_RS97       # RS97 device build
└── Makefile            # Generic/development build
```

---

## Build System

### Prerequisites
- **GCWZero Toolchain** (for RG350): `/opt/gcw0-toolchain/usr`
- MIPS cross-compiler: `mipsel-linux-gcc`
- SDL development libraries (cross-compiled)
- `mksquashfs` for OPK packaging

### Build Commands

```bash
# Build for RG350 (primary target)
make -f Makefile_RG350

# Clean build artifacts
make -f Makefile_RG350 clean

# Clean everything including GUI library
make -f Makefile_RG350 reallyclean

# Build for PC (testing/development)
make -f Makefile_PC

# Create distributable OPK package (after building)
cd dist && ./make_opk.sh
```

### Build Process
1. Compiles ~50 source files (.cc and .c)
2. Builds `gui/libeg.a` (custom GUI framework)
3. Links to create `beebem` binary
4. OPK packaging creates `beebem.opk` via SquashFS

### Key Compiler Flags (RG350)
- `-march=mips32 -mtune=mips32r2` - MIPS32 architecture
- `-O3` - High optimization
- `-DGP2X=1` - Enables GP2X/handheld-specific code paths
- `-DSOUNDSUPPORT` - Enables audio emulation

---

## Source Code Architecture

### Core Emulator Components

| File | Purpose |
|------|---------|
| `6502core.cc/h` | MOS 6502 CPU emulation (instruction execution, cycle counting) |
| `beebmem.cc/h` | 64KB RAM, ROM banking, memory-mapped I/O |
| `video.cc/h` | Video output (MODE 0-7, including Teletext MODE 7) |
| `beebsound.cc/h` | Sound chip emulation with SDL audio |
| `sysvia.cc/h` | System VIA (interrupt controller, peripherals) |
| `uservia.cc/h` | User VIA (expansion port) |
| `disc8271.cc/h` | 8271 Floppy Disk Controller |

### Input Handling

| File | Purpose |
|------|---------|
| `keyboard.cc/h` | Physical keyboard/button input translation |
| `keyboardmapper.cc/h` | Parses `.kbd` mapping files |
| `stick.cc/h` | Joystick/D-Pad handling (CRITICAL, MULTI, HORIZONTAL, VERTICAL modes) |
| `virtualkeyboard.cc/h` | On-screen keyboard for handheld |

### UI and Configuration

| File | Purpose |
|------|---------|
| `beebconfig.cc/h` | Configuration parsing and management |
| `beebem_pages.cc/h` | Main menu UI pages |
| `fileselector.cc/h` | File browser for disc images |
| `messagebox.cc/h` | Dialog boxes |
| `uefstate.cc/h` | Save/load state (UEF format) |

### Platform Abstraction

| File | Purpose |
|------|---------|
| `main.cc` | Entry point and main event loop |
| `sdl.cc/h` | SDL initialization, GP2X hardware control |
| `beebwin.cc/h` | Window/framebuffer management |
| `port.h` | Platform-specific type definitions |

### GUI Framework (gui/ directory)
Self-contained widget library ("Economy GUI") with:
- Base: `widget.c`, `window.c`
- Widgets: `button.c`, `label.c`, `tickbox.c`, `slidebar.c`, etc.
- Graphics: `graphics.c`, `graphics_font.c`, `image.c`
- Skinning: `skin.c`

---

## Code Conventions

### File Extensions
- `.cc` - C++ source files
- `.c` - C source files
- `.h` - Header files (shared between C and C++)

### Naming Conventions
- Functions: `CamelCase` (e.g., `BeebKeyDown`, `Init6502core`)
- Variables: `snake_case` or `camelCase` (mixed throughout legacy code)
- Macros: `UPPER_SNAKE_CASE` (e.g., `BEEBREADMEM_FAST`, `SOUNDSUPPORT`)
- Type definitions: `CamelCaseT` suffix (e.g., `CycleCountT`)

### Platform Conditionals
```c
#ifdef GP2X        // GP2X/RG350 handheld-specific code
#ifdef SOUNDSUPPORT // Audio enabled
#ifdef USE_DMA      // DMA support (optional)
```

### Memory Access Patterns
Use macros for fast BBC memory access:
```c
BEEBREADMEM_FAST(address)   // Read from BBC memory
BEEBWRITEMEM_FAST(address, value)  // Write to BBC memory
```

### License Headers
All source files must include the BeebEm license header block at the top.

---

## Configuration Files

### startup.cnf
Loaded once at startup. Contains:
- File locations (fonts, graphics, ROMs)
- Video settings (VSCALE, ORIENTATION)
- Audio settings (VOLUME)
- CPU speed (SPEED: 150-240 MHz)
- Default button mappings
- Floppy drive protection (FD0_TAB, FD1_TAB)

### Keyboard Mapping Files (.kbd)
Located in `dist/config/`:
- `default.kbd` - Loaded first (defaults)
- `forced.kbd` - Loaded after disc-specific .kbd (overrides)

Per-disc `.kbd` files can customize button mappings for specific games.

### romimg.rc
ROM banking configuration in `dist/config/`.

---

## Key Development Patterns

### Event Loop (main.cc)
The main loop in `main.cc` handles:
1. SDL event polling (keyboard, joystick, quit)
2. CPU cycle execution (`Exec6502Instruction()`)
3. Virtual keyboard auto-repeat
4. Screen updates

### SDL Event Mapping
Handheld buttons are mapped via:
1. `SDL_JOYBUTTONDOWN`/`SDL_JOYBUTTONUP` events
2. `gp2xButtonToSDLK()` translation
3. `HandleButtonPressForKeysym()` for BBC key emulation

### Screen Orientation
Supports "flipped" mode where device is held upside-down:
- `mainWin->ScreenIsReversed()` checks orientation
- Button mappings swap (e.g., UP becomes DOWN)
- Graphics render upside-down

### State Management
- Save states use UEF (Universal Emulator Format)
- Functions: `SaveUEFState()`, `LoadUEFState()`
- Includes CPU state, memory, VIA state, disc state

---

## Testing and Debugging

### PC Build for Testing
Use the PC Makefile for development/testing without hardware:
```bash
make -f Makefile_PC
./beebem [discimage.ssd]
```

### Debug Output
The codebase uses `printf()` for debug logging (visible on console).

### Key Debug Controls
- `SDLK_TAB` - Open menu
- `SDLK_BACKSPACE` - Toggle virtual keyboard

---

## Important Notes for AI Assistants

### When Modifying Code
1. **Preserve license headers** - All files must retain the BeebEm license block
2. **Platform conditionals** - Wrap platform-specific code in `#ifdef GP2X` etc.
3. **Test multiple platforms** - Changes should work on RG350, PC, and other targets
4. **Memory constraints** - RG350 has limited RAM; avoid large allocations

### Critical Files
- `6502core.cc` - CPU timing is critical; changes affect all games
- `beebmem.cc` - Memory mapping must match BBC Micro hardware exactly
- `video.cc` - Frame timing affects display quality

### Build Verification
After changes:
```bash
make -f Makefile_RG350 clean && make -f Makefile_RG350
```

### Common Pitfalls
- SDL1.2 API (not SDL2) - check function signatures
- Mixed C/C++ - some files are `.c` (pure C), others are `.cc` (C++)
- GUI library is C only - no C++ features in `gui/` directory
- Cycle-accurate timing is important for game compatibility

---

## ROM Requirements

Users must provide BBC Micro ROMs (not included):
- `os12` - BBC Model B Operating System v1.2
- `basic` - BBC BASIC v2
- `acorn_dnfs` - Acorn DNFS 1.2

Place in `~/.beebem/roms/` on the device.

---

## External Resources

- Original BeebEm Unix: http://beebem-unix.bbcmicro.com/
- RS-97 port source: https://github.com/thefossilrecord/beebem-rs97
- GCWZero toolchain: http://www.gcw-zero.com/develop
