# AGENTS.md

## Project Overview
Slint-based UI application for Aurora OS (Russian mobile OS). Test browser using Servo engine.
- **Language:** Rust (edition 2024)
- **UI Framework:** Slint v1.15.1 with Skia renderer
- **Package:** `com.lmaxyz.servo_aura`

## Directory Structure
```
servo_aura/
├── src/main.rs           # Entry point
├── ui/appwindow.slint    # Main UI definition
├── rpm/                  # RPM packaging
├── .cargo/config.toml    # Cargo rustflags
├── Cargo.toml            # Package config
├── Cross.toml            # Cross-compilation config
├── build.rs              # Build script (compiles .slint)
└── *_build.sh            # Build scripts
```

## Build/Lint/Test Commands
| Command | Description |
|---------|-------------|
| `cargo build` | Debug build |
| `cargo build --release` | Release build |
| `cargo check` | Type-check without building |
| `cargo test` | Run tests |
| `cargo fmt` | Format code |
| `cargo clippy` | Run linting |

### Cross-Compilation
| Command | Description |
|---------|-------------|
| `cross build --release --target aarch64-unknown-linux-gnu` | Build for aarch64 |
| `cross build --release --target armv7-unknown-linux-gnueabihf` | Build for ARMv7 |
| `./aarch64_build.sh` | Full aarch64 build with RPM |
| `./arm_build.sh` | Full ARM build with RPM |

### Build Requirements
- **Aurora PSDK:** Set `PSDK_DIR` environment variable
- **cross-rs:** `cargo install cross`
- **Docker:** Required by cross-rs

### Running a Single Test
```bash
cargo test <test_name>           # Run specific test
cargo test --lib                # Library tests only
cargo test --doc                # Doc tests only
```

## Code Style Guidelines
### General Conventions
- Follow standard Rust idioms and conventions
- Use Rust 2024 edition features when appropriate
- No explicit `rustfmt.toml` - uses default rustfmt
- 4-space indentation in `.slint` files

### Rust Code Style
```rust
// Use turbofish for generic type annotations
let result: Result<(), Error> = do_something();

// Use ? operator for error propagation
fn load_config() -> Result<Config, Error> {
    let file = File::open("config.toml")?;
    Ok(parse(file)?)
}
```

### Imports
```rust
use std::collections::HashMap;
use std::fs::File;
use slint::{ComponentHandle, SharedString};
use std::io::{Read, Write};
```

### Naming Conventions
| Type | Convention | Example |
|------|------------|---------|
| Modules | snake_case | `mod servo_engine;` |
| Structs/Enums/Traits | PascalCase | `struct BrowserWindow` |
| Functions | snake_case | `fn load_url(url)` |
| Variables | snake_case | `let content_length` |
| Constants | SCREAMING_SNAKE_CASE | `const MAX_RETRIES: u32 = 3;` |

### Error Handling
```rust
// Prefer Result over panics for recoverable errors
fn initialize() -> Result<Browser, InitError> { ... }

// Use ? operator for error propagation
fn process() -> Result<(), Error> {
    let data = read_file()?;
    Ok(process_data(data)?)
}
```

### Slint UI Files (.slint)
```slint
import { Button, VerticalBox } from "std-widgets.slint";

export component MyWindow inherits Window {
    title: "Application";
    in-out property <string> title: "Default";

    VerticalBox {
        Text { text: "Hello"; font-size: 16px; }
    }
}
```

### Comments
```rust
// Brief single-line comments
/// Doc comments for public API
/// # Examples
/// ```
/// let x = example();
/// ```
```

## Project-Specific Guidelines
### Aurora OS Specifics
- Use Wayland-compatible backends (configured by default)
- Set `SLINT_SCALE_FACTOR` for high-DPI displays
- Test on actual Aurora OS device when possible

### Dependencies
- **slint**: Primary UI framework
- **Patched crates**: Custom forks of `winit` and `glutin` for Aurora compatibility
- Do not update patched dependencies without testing

### Build Script (build.rs)
```rust
fn main() {
    slint_build::compile("ui/appwindow.slint").unwrap();
}
```
Build script auto-compiles `.slint` files. After modifying UI, rebuild normally.

### RPM Packaging
- Desktop entry: `rpm/com.lmaxyz.servo_aura.desktop`
- Spec file: `rpm/com.lmaxyz.servo_aura.spec`
- Libraries bundled in `rpm/lib/`

## Common Tasks
| Task | Command |
|------|---------|
| Add UI component | Edit `ui/appwindow.slint`, then `cargo build` |
| Add Rust module | Create `src/new_module.rs`, add `mod new_module;` to `main.rs` |
| Run dev build | `cargo build --release && ./target/release/servo_aura` |
| Build RPM | `./aarch64_build.sh` or `./arm_build.sh` |
