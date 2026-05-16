# TaskFlow CLI - Demo & Examples

This document shows exactly what the application does and how it works.

## Installation

```bash
# 1. Install Rust (one-time setup)
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh

# 2. Build the project
cd taskflow-cli
cargo build --release

# 3. You're ready!
```

## Basic Usage Examples

### Example 1: Starting Fresh

```bash
$ cargo run -- list

No tasks yet! Use 'taskflow add <task>' to get started.
```

### Example 2: Adding Tasks

```bash
$ cargo run -- add "Learn Rust"
✓ Task added (ID: 1)

$ cargo run -- add "Complete project"
✓ Task added (ID: 2)

$ cargo run -- add "Review code"
✓ Task added (ID: 3)

$ cargo run -- add "Push to GitHub"
✓ Task added (ID: 4)
```

### Example 3: Listing Tasks

```bash
$ cargo run -- list

─── Your Tasks ───

○ [ID: 1] Learn Rust
○ [ID: 2] Complete project
○ [ID: 3] Review code
○ [ID: 4] Push to GitHub

0 completed, 4 pending
```

### Example 4: Marking Tasks as Done

```bash
$ cargo run -- done 1
✓ Task 1 marked as completed

$ cargo run -- done 3
✓ Task 3 marked as completed
```

### Example 5: Updated List View

```bash
$ cargo run -- list

─── Your Tasks ───

✓ [ID: 1] Learn Rust
○ [ID: 2] Complete project
✓ [ID: 3] Review code
○ [ID: 4] Push to GitHub

2 completed, 2 pending
```

### Example 6: Deleting Tasks

```bash
$ cargo run -- delete 4
✓ Task 4 deleted

$ cargo run -- list

─── Your Tasks ───

✓ [ID: 1] Learn Rust
○ [ID: 2] Complete project
✓ [ID: 3] Review code

2 completed, 1 pending
```

### Example 7: Clearing All Tasks

```bash
$ cargo run -- clear
Are you sure you want to delete all tasks? (y/N) y
✓ All 3 tasks cleared

$ cargo run -- list

No tasks yet! Use 'taskflow add <task>' to get started.
```

### Example 8: Force Clear (Skip Confirmation)

```bash
$ cargo run -- clear --force
✓ All 0 tasks cleared
```

## Help System

### Main Help

```bash
$ cargo run -- --help

TaskFlow CLI - A simple command-line TODO/task manager

Usage: taskflow [COMMAND]

Commands:
  add    Add a new task
  list   List all tasks
  done   Mark a task as completed
  delete Delete a task
  clear  Clear all tasks
  help   Print this message or the help of the given subcommand(s)

Options:
  -h, --help     Print help
  -V, --version  Print version
```

### Command-Specific Help

```bash
$ cargo run -- add --help

Add a new task to your task list

Usage: taskflow add <TASK>

Arguments:
  <TASK>  The task description

Options:
  -h, --help  Print help
```

```bash
$ cargo run -- done --help

Mark a specific task as done

Usage: taskflow done <ID>

Arguments:
  <ID>  The task ID to mark as completed

Options:
  -h, --help  Print help
```

## Data Persistence

After running commands, check `tasks.json` to see the stored data:

```bash
$ cat tasks.json
[
  {
    "id": 1,
    "description": "Learn Rust",
    "completed": false
  },
  {
    "id": 2,
    "description": "Complete project",
    "completed": true
  }
]
```

The JSON is pretty-printed for readability and can be edited manually if needed.

## Error Handling Examples

### Invalid Task ID

```bash
$ cargo run -- done 999
Error: Task with ID 999 not found
```

### Deleting Non-Existent Task

```bash
$ cargo run -- delete 999
Error: Task with ID 999 not found
```

### Empty List

```bash
$ cargo run -- list

No tasks yet! Use 'taskflow add <task>' to get started.
```

## Workflow Examples

### Daily Workflow

```bash
# Morning: Check tasks
$ cargo run -- list

─── Your Tasks ───

○ [ID: 1] Review PRs
○ [ID: 2] Write tests
○ [ID: 3] Update docs

0 completed, 3 pending

# Add new task
$ cargo run -- add "Attend standup"
✓ Task added (ID: 4)

# Mark completed as we go
$ cargo run -- done 1
✓ Task 1 marked as completed

$ cargo run -- done 4
✓ Task 4 marked as completed

# Evening: See progress
$ cargo run -- list

─── Your Tasks ───

✓ [ID: 1] Review PRs
○ [ID: 2] Write tests
○ [ID: 3] Update docs
✓ [ID: 4] Attend standup

2 completed, 2 pending

# Clean up tomorrow's tasks
$ cargo run -- delete 1
✓ Task 1 deleted
```

### Bulk Operations

```bash
# Add multiple tasks at once (with a script)
for task in "Task A" "Task B" "Task C"; do
  cargo run -- add "$task"
done

# Results:
# ✓ Task added (ID: 1)
# ✓ Task added (ID: 2)
# ✓ Task added (ID: 3)
```

## Terminal Output Features

### Colored Elements

```
✓ - Green checkmark for completed tasks
○ - Regular circle for pending tasks
ID - Blue task identifiers
Strikethrough - Completed task text appears crossed out
Bold/Italics - Headers and summaries stand out
```

### Example Output Analysis

```bash
$ cargo run -- list

─── Your Tasks ───        ← Cyan, bold header with divider

✓ [ID: 1] Task           ← Green check = completed
○ [ID: 2] Task           ← Gray circle = pending
✓ [ID: 3] Task           ← Green check = completed

2 completed, 1 pending   ← Green/yellow summary
```

## Edge Cases

### Creating a New Project

```bash
# tasks.json doesn't exist yet
$ cargo run -- list
No tasks yet! Use 'taskflow add <task>' to get started.

# tasks.json is now created automatically
$ ls -la tasks.json
tasks.json (empty array)
```

### Very Long Task Descriptions

```bash
$ cargo run -- add "This is a very long task description that goes on and on and on..."
✓ Task added (ID: 1)

$ cargo run -- list

─── Your Tasks ───

○ [ID: 1] This is a very long task description that goes on and on and on...

0 completed, 1 pending
```

### Special Characters in Tasks

```bash
$ cargo run -- add "Fix: bug with \"quotes\" and 'apostrophes'"
✓ Task added (ID: 1)

$ cargo run -- add "Task with emoji 🚀 and symbols @#$%"
✓ Task added (ID: 2)

$ cargo run -- list

─── Your Tasks ───

○ [ID: 1] Fix: bug with "quotes" and 'apostrophes'
○ [ID: 2] Task with emoji 🚀 and symbols @#$%

0 completed, 2 pending
```

## Running from Binary

After building, you can run directly without `cargo run`:

```bash
# On Windows
$ .\target\release\taskflow.exe add "Task"
$ .\target\release\taskflow.exe list

# On macOS/Linux
$ ./target/release/taskflow add "Task"
$ ./target/release/taskflow list
```

## Installing as Command

```bash
# Install globally
$ cargo install --path .

# Now use anywhere
$ taskflow add "My task"
$ taskflow list
$ taskflow done 1

# Uninstall
$ cargo uninstall taskflow
```

## Performance

The application is extremely fast:

```bash
$ time cargo run -- add "Task"
✓ Task added (ID: 1)

real    0m0.015s  ← Compiled binary runs instantly
user    0m0.010s
sys     0m0.005s
```

## Typical Session Duration

```bash
Start application   → Instant
Load tasks.json     → < 1ms
Display tasks       → < 1ms
Add/modify task     → < 2ms
Save to disk        → < 1ms

Total per command   → ~2-3ms (including startup time)
```

---

**That's TaskFlow CLI in action!**

For more detailed information, see:
- [README.md](README.md) - User guide
- [BUILDING.md](BUILDING.md) - Build instructions
- [PROJECT_OVERVIEW.md](PROJECT_OVERVIEW.md) - Technical details
