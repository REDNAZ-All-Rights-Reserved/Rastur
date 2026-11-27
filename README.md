# Rastur

**Rastur** is a custom programming language and execution environment evleoped by REDNAZ. It allows users to create and execute programs using `.rtr` files.

Rastur uses a coordinate-based instruction system built around functions, cursor movement, and pixel drawing.

## Features

- Custom `.rtr` programming language.
- Function-based program structure.
- Coordinate-based cursor movement.
- Pixel drawing using hexadecimal RGB colors.
- Function references and execution.
- ZIP-based project importing.
- Project manifests for organizing multiple source files.
- EXE packaging for distributing programs.
- Automatic `.rtr` file association on Windows.

## Installation

1. Visit the [Releases](../../releases) page.
2. Download `setup.exe` and the accompanying published application files.
3. Run `setup.exe`.
4. Follow the installation wizard.
5. Launch Rastur.

Rastur requires Windows and a compatible version of Microsoft .NET Framework.

## Using Rastur

When Rastur is opened normally, it displays the project interface.

From there, users can import projects and build executable programs.

### Opening `.rtr` Files

Rastur source files use the `.rtr` extension.

You can open a `.rtr` file by double-clicking it after installing Rastur. Windows will launch Rastur and pass the selected file to the application.

### Writing Programs

Rastur programs are organized into functions.

A function follows this structure:

```text
function( "main"
begin
    cursor.goto(10,10)
    cursor.draw(#FF0000)
end
)
```

The function declaration specifies its name. Instructions are placed between `begin` and `end`.

### Available Instructions

| Instruction | Description |
|---|---|
| `cursor.goto(x,y)` | Moves the cursor to the specified coordinates. |
| `cursor.draw(#RRGGBB)` | Draws a pixel using the specified hexadecimal RGB color. |
| `ref #function_name` | References another function. |
| `cursor.assign` | Assigns a referenced function to the current coordinate. |
| `cursor.run` | Executes the function assigned to the current coordinate. |

### Functions

Functions let programs organize instructions into reusable sections.

The `main` function is the program's entry point.

Additional functions can be referenced and executed using Rastur's function instructions.

## ZIP Projects

Rastur supports ZIP-based projects containing multiple `.rtr` files.

A project includes a `manifest.json` file that identifies the project and its source files.

Example project structure:

```text
ExampleProgram.zip
│
├── manifest.json
├── main.rtr
│
├── functions/
│   ├── colors.rtr
│   └── drawing.rtr
│
└── other/
    └── utilities.rtr
```

### Project Manifest

The manifest describes the project name, version, entry point, and included source files.

Example:

```json
{
    "name": "Example Program",
    "version": "1.0.0",
    "entry": "main.rtr",
    "sources": [
        "main.rtr",
        "functions/colors.rtr",
        "functions/drawing.rtr",
        "other/utilities.rtr"
    ]
}
```

### Importing a Project

1. Open Rastur.
2. Select **Import ZIP Project**.
3. Choose the project ZIP file.
4. Rastur loads the manifest and source files.

### Building an Executable

Rastur includes an executable packaging feature.

1. Open Rastur.
2. Import your ZIP project.
3. Select **Build EXE**.
4. Choose where to save the executable.
5. Distribute the generated EXE.

The generated executable packages the Rastur runtime and project together, allowing the program to launch through Rastur without requiring users to manually import the original ZIP.

## Requirements

- Windows
- Microsoft .NET Framework 4.7.2 or a compatible newer version

## Support

For bug reports, questions, or suggestions, visit the repository's [Issues](../../issues) page.

## Credits

**Rastur** is developed and maintained by **REDNAZ**.

[REDNAZ on GitHub](https://github.com/REDNAZ-All-Rights-Reserved)
