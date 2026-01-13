# mpremote: MicroPython Remote Control

`mpremote` is a command-line tool for interacting with MicroPython devices over a serial connection. It is the official and recommended tool for managing files, running code, and accessing the REPL on your MicroPython microcontroller.

If you're using `mpremote`, then good for you! If you are not, you should. No matter if you are just starting out or are an experienced MicroPython developer, incorporating the mpremote into your workflow will make your life easier. Here is a simple tutorial to help you get started.

## Features

- **Auto-connection:** Automatically detects and connects to the first available USB serial device.
- **Filesystem Management:** List, read, write, and delete files on the device.
- **Code Execution:** Run local scripts, execute string commands, or evaluate expressions directly on the device.
- **REPL Access:** Seamlessly enter the MicroPython Read-Eval-Print Loop.
- **Mounting:** Mount a local directory to the device, allowing it to access local files.
- **Package Management:** Install packages using `mip`.
- **Shortcuts:** Convenient aliases for common serial ports and commands.

## Installation

You can install `mpremote` via pip:

```bash
pip install --user mpremote
```

## Quick Start

Connect to the first available device and enter REPL:

```bash
mpremote
```

List files on the device:

```bash
mpremote ls
```

Run a local script `main.py` on the device:

```bash
mpremote run main.py
```

## Comparison with Other Tools

Here is how `mpremote` stacks up against other popular MicroPython tools:

### mpremote vs. rshell
-   **mpremote (Pros):** Official tool, faster development cycle with `mount`, auto-connection, package management (`mip`), supports command chaining.
-   **rshell (Pros):** Better for boards that don't expose a USB mass storage device, familiar shell-like interface for some.
-   **Verdict:** Use `mpremote` for modern workflows; `rshell` is great for specific legacy needs or non-standard setups.

### mpremote vs. Thonny
-   **mpremote (Pros):** CLI-based (faster for experienced users), scriptable, easy to integrate into CI/CD pipelines.
-   **Thonny (Pros):** GUI-based (beginner-friendly), built-in debugger, visual package manager, excellent for learning.
-   **Verdict:** Use `Thonny` if you are a beginner or prefer a GUI. Use `mpremote` for advanced development, automation, and command-line preference.

### mpremote vs. Pymakr
-   **mpremote (Pros):** Lightweight, minimal setup, works with any editor.
-   **Pymakr (Pros):** deeply integrated into VS Code/Atom, project management features.
-   **Verdict:** `Pymakr` is good if you want a full IDE experience inside VS Code. `mpremote` is better for a lightweight, editor-agnostic approach.

## Documentation

For a detailed guide on how to use `mpremote`, please refer to the [User Manual](User_Manual.md) and [Usage Examples](EXAMPLES.md).

For the official documentation, visit: [https://docs.micropython.org/en/latest/reference/mpremote.html](https://docs.micropython.org/en/latest/reference/mpremote.html)
