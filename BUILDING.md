# Building TaskFlow CLI

This document provides detailed instructions for setting up and building the TaskFlow CLI project.

## Quick Start (TL;DR)

```bash
# Install Rust (one-time setup)
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh

# Build and run
cargo build --release
cargo run -- --help
```

## System Requirements

- **Operating System**: Windows, macOS, or Linux
- **RAM**: Minimum 2GB (recommended 4GB+)
- **Disk Space**: ~5GB for Rust toolchain + 500MB for this project
- **Internet Connection**: Required for downloading dependencies

## Step-by-Step Installation

### 1. Install Rust

#### On Windows:
1. Download the installer from https://rustup.rs/
2. Run `rustup-init.exe`
3. Press Enter to use default installation
4. Close and reopen your terminal
5. Verify installation:
   ```
   rustc --version
   cargo --version
   ```

#### On macOS/Linux:
1. Open terminal and run:
   ```bash
   curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
   ```
2. Follow the prompts
3. Run:
   ```bash
   source $HOME/.cargo/env
   ```
4. Verify installation:
   ```bash
   rustc --version
   cargo --version
   ```

### 2. Navigate to Project Directory

```bash
cd taskflow-cli
```

### 3. Build the Project

#### Debug build (faster compilation):
```bash
cargo build
```
Output: `target/debug/taskflow`

#### Release build (optimized, slower compilation):
```bash
cargo build --release
```
Output: `target/release/taskflow`

**Recommended**: Use release build for actual use, debug build for development.

## Running the Project

### Method 1: Via cargo run (Recommended)
```bash
cargo run -- add "Task description"
cargo run -- list
cargo run -- done 1
cargo run -- delete 1
```

### Method 2: Direct binary execution
After building, run the binary directly:

**On Windows:**
```
target\release\taskflow.exe add "Task"
target\release\taskflow.exe list
```

**On macOS/Linux:**
```bash
./target/release/taskflow add "Task"
./target/release/taskflow list
```

### Method 3: Install as system command
```bash
cargo install --path .
taskflow add "Task"
taskflow list
```

## Troubleshooting

### "cargo: command not found"
**Solution**: Rust is not in your PATH. Close and reopen your terminal, or restart your computer.

### Compilation takes forever
**Solution**: First build takes longest (downloads dependencies). Subsequent builds are faster. Use a faster machine or run on Linux/macOS which compile faster.

### "Permission denied" errors
**Solution**: On macOS/Linux, you may need to use `sudo` or adjust file permissions:
```bash
chmod +x target/release/taskflow
```

### JSON file errors
**Solution**: Delete `tasks.json` and let the app recreate it:
```bash
rm tasks.json
cargo run -- list
```

### Out of disk space
**Solution**: The Rust toolchain takes ~5GB. Clean up other files or use a computer with more space.

## Project Structure Verification

After successful build, you should have:

```
taskflow-cli/
├── Cargo.toml              ✓ Project manifest
├── Cargo.lock              ✓ Dependency lock file
├── README.md               ✓ User documentation
├── BUILDING.md             ✓ This file
├── .gitignore              ✓ Git ignore patterns
├── src/
│   ├── main.rs             ✓ CLI entry point
│   ├── lib.rs              ✓ Library root
│   ├── models.rs           ✓ Task structure
│   ├── storage.rs          ✓ File I/O
│   └── commands.rs         ✓ Command handlers
├── target/
│   ├── release/
│   │   └── taskflow        ✓ Compiled binary
│   └── debug/
│       └── taskflow        ✓ Debug binary
└── tasks.json              ✓ Created after first run
```

## Development Workflow

### Check for compilation errors (fast):
```bash
cargo check
```

### Format code:
```bash
cargo fmt
```

### Run code linter:
```bash
cargo clippy
```

### Run tests:
```bash
cargo test
```

### View documentation:
```bash
cargo doc --open
```

### Clean build artifacts:
```bash
cargo clean
```

## Platform-Specific Notes

### Windows
- Use PowerShell or Command Prompt
- Binary output: `target\release\taskflow.exe`
- Tasks file: `tasks.json` in current directory

### macOS
- Requires Xcode Command Line Tools
- May take longer to compile first time
- Binary output: `target/release/taskflow`

### Linux
- Fastest compilation
- Binary output: `target/release/taskflow`
- May need to install `build-essential` package:
  ```bash
  sudo apt-get install build-essential
  ```

## Next Steps

1. ✅ Install Rust
2. ✅ Run `cargo build --release`
3. ✅ Test with `cargo run -- add "My first task"`
4. ✅ Check README.md for usage examples
5. ✅ Explore the code in `src/` directory
6. ✅ Try modifying features (add priority levels, due dates, etc.)

## Additional Resources

- [Rust Book](https://doc.rust-lang.org/book/) - Official Rust documentation
- [Cargo Guide](https://doc.rust-lang.org/cargo/) - Cargo package manager
- [Rust by Example](https://doc.rust-lang.org/rust-by-example/) - Interactive Rust examples
- [Rust API Guidelines](https://rust-lang.github.io/api-guidelines/) - Best practices

---

**Happy coding! 🦀**
