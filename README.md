# `siphome-docgen` (`generate_api_docs.py`)

Zero-dependency Python CLI utility that parses C# source files and XML documentation comments (`///`) to generate a clean, structured Markdown API reference (`API_REFERENCE.md`). Built primarily for Unity Package Manager (UPM) packages and C# libraries.

## Features

- **Zero External Dependencies:** Uses only the Python standard library (`argparse`, `json`, `re`, `xml.etree.ElementTree`, `pathlib`).
- **Auto-Detection:** Automatically reads the package name from `package.json` in the current working directory (falls back to the directory name).
- **Comprehensive C# Parsing:** Extracts `public` classes, structs, interfaces, enums, records, delegates, fields, constants, properties, constructors, methods, events, operators, inheritance/implementations, and attributes.
- **Rich XML Doc Support:** Converts `<summary>`, `<remarks>`, `<returns>`, `<value>`, `<param>`, `<typeparam>`, `<exception>`, `<example>`, `<inheritdoc/>`, `<see cref="..."/>`, `<paramref/>`, `<c>`, `<code>`, and `<para>` tags into Markdown tables and blocks.
- **Cross-Platform Global CLI Installer:** Built-in `--install` flag registers a global command (`siphome-docgen` by default) in Windows (`%LOCALAPPDATA%` + User `PATH` & `App Paths`) or creates a symlink in `~/.local/bin` on macOS/Linux.

## Requirements

- **Python 3.10+** (uses union type hints such as `ET.Element | None`)

## Installation

### Global CLI Installation

Run the script once with `--install` to register the `siphome-docgen` command globally:

```bash
python generate_api_docs.py --install
```

You can also specify a custom command name:

```bash
python generate_api_docs.py --install --command-name my-docgen
```

- **Windows:** Creates `%LOCALAPPDATA%\Siphome\DocGen\siphome-docgen.cmd`, adds the directory to `HKCU\Environment\Path`, and registers it under `App Paths`. Restart your terminal after installation.
- **macOS / Linux:** Marks `generate_api_docs.py` as executable and symlinks it into `~/.local/bin/siphome-docgen`.

## Usage

Run from the root directory of your repository or Unity package:

```bash
siphome-docgen
```

Or run directly via Python without installing:

```bash
python generate_api_docs.py
```

### CLI Options

| Flag | Default | Description |
| :--- | :--- | :--- |
| `--runtime-dir` | `Runtime` | Relative path to the directory containing C# source files (`.cs`). |
| `--output-file` | `docs/API_REFERENCE.md` | Relative output path for the generated Markdown file. |
| `--package-name` | Auto (`package.json`) | Overrides the package title in the document header. |
| `--install` | `False` | Installs/links the tool globally on the current OS and exits. |
| `--command-name` | `siphome-docgen` | Command name used when `--install` is specified. |

### Examples

Generate documentation using default paths (`Runtime/` -> `docs/API_REFERENCE.md`):

```bash
siphome-docgen
```

Specify custom source directory, output path, and package name:

```bash
siphome-docgen --runtime-dir Assets/Scripts --output-file API.md --package-name com.example.core
```
