# TaskFlow CLI - Task Manager

A simple, beginner-friendly command-line TODO/task manager written in Rust.

## Features

- ✨ **Add tasks** - Create new tasks with simple descriptions
- 📋 **List tasks** - Display all tasks with completion status
- ✅ **Mark tasks as done** - Track completed work
- 🗑️ **Delete tasks** - Remove unwanted tasks
- 💾 **Persistent storage** - Tasks are saved to `tasks.json`
- 🎨 **Colored output** - Beautiful terminal interface
- ⚡ **Fast and lightweight** - Built in Rust

## Prerequisites

- Rust 1.70 or later (get it from [https://rustup.rs/](https://rustup.rs/))
- Cargo (comes with Rust)

## Installation & Build

1. **Navigate to the project directory:**
   ```bash
   cd taskflow-cli
   ```

2. **Build the project:**
   ```bash
   cargo build --release
   ```

   The compiled binary will be at `target/release/taskflow`

3. **Optional: Install globally**
   ```bash
   cargo install --path .
   ```

## Usage

### Basic Commands

#### Add a task
```bash
cargo run -- add "Buy groceries"
cargo run -- add "Complete Rust project"
```

#### List all tasks
```bash
cargo run -- list
```

#### Mark a task as completed
```bash
cargo run -- done 1
```

#### Delete a task
```bash
cargo run -- delete 1
```

#### Clear all tasks
```bash
cargo run -- clear        # Interactive confirmation
cargo run -- clear --force # Skip confirmation
```

### If installed globally
If you ran `cargo install --path .`, you can use:
```bash
taskflow add "My task"
taskflow list
taskflow done 1
taskflow delete 1
```

### Help
```bash
cargo run -- --help
cargo run -- add --help
```

## Project Structure

```
taskflow-cli/
├── Cargo.toml              # Project configuration and dependencies
├── src/
│   ├── main.rs             # CLI entry point and argument parsing
│   ├── lib.rs              # Library root
│   ├── models.rs           # Task data structure
│   ├── storage.rs          # JSON file I/O operations
│   └── commands.rs         # Command implementations
├── README.md               # This file
└── tasks.json             # Generated: Your saved tasks (created automatically)
```

## How It Works

1. **Task Storage**: Tasks are stored in `tasks.json` in the current directory
2. **Unique IDs**: Each task gets a unique ID for identification
3. **Completion Tracking**: Tasks can be marked complete without deletion
4. **Auto-creation**: `tasks.json` is created automatically on first run
5. **Pretty Output**: Completed tasks are shown with strikethrough text

## Example Session

```bash
$ cargo run -- add "Learn Rust"
✓ Task added (ID: 1)

$ cargo run -- add "Build a project"
✓ Task added (ID: 2)

$ cargo run -- list
─── Your Tasks ───

○ [ID: 1] Learn Rust
○ [ID: 2] Build a project

0 completed, 2 pending

$ cargo run -- done 1
✓ Task 1 marked as completed

$ cargo run -- list
─── Your Tasks ───

✓ [ID: 1] Learn Rust
○ [ID: 2] Build a project

1 completed, 1 pending
```

## Error Handling

The application handles various error scenarios gracefully:
- Missing `tasks.json` file (auto-created)
- Invalid task IDs
- Corrupted JSON file (error message provided)
- File permission issues

No panics occur during normal usage.

## Development

### Run in debug mode
```bash
cargo run -- list
```

### Run tests (if added)
```bash
cargo test
```

### Format code
```bash
cargo fmt
```

### Lint code
```bash
cargo clippy
```

### Release build (optimized)
```bash
cargo build --release
```

## Dependencies

- **serde** - Serialization/deserialization framework
- **serde_json** - JSON support for serde
- **clap** - Command-line argument parsing (derive macros)
- **colored** - Colored terminal output

## Learning Resources

This project demonstrates:
- ✅ Rust CLI application structure
- ✅ Module organization in Rust
- ✅ Error handling with `Result` types
- ✅ File I/O operations
- ✅ JSON serialization with serde
- ✅ Command-line argument parsing with clap
- ✅ Using external crates

## Future Enhancements

Possible improvements for learning:
- Add due dates to tasks
- Task categories/tags
- Priority levels
- Task search functionality
- Export tasks to CSV
- Database backend (SQLite)

## Tips for Beginners

1. **Read the error messages** - Rust provides very helpful error messages
2. **Use `cargo check`** - Quickly check for compilation errors without building
3. **Explore the modules** - Each file demonstrates different Rust concepts
4. **Modify the code** - Try adding features or changing the output format
5. **Run `cargo doc --open`** - View documentation for dependencies

## License

This project is free to use for educational purposes.

---

**Made with ❤️ for learning Rust**
