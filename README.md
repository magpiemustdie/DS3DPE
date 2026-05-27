# DS3 GPARAM Editor (DS3GPE)

A graphical editor for Dark Souls 3 GPARAM files built with ImGui, Veldrid, and SoulsFormats.

## Features

- **Load GPARAM files**: Open individual `.gparam` or `.fltparam` files
- **Batch loading**: Load all GPARAM files from a directory
- **Recent files**: Quick access to last 10 opened files
- **Memory scanning**: Connect to Dark Souls 3 and scan for GPARAM files in game memory
- **View and edit**: Browse params, fields, and values with an intuitive UI
- **Type support**: Full support for all GPARAM field types:
  - Numeric types: sbyte, byte, short, ushort, int, uint, float, double
  - Boolean values
  - Vectors: Vector2, Vector3, Vector4
  - Colors with color picker
- **Save changes**: Write modified GPARAM files back to disk
- **Cross-platform**: Runs on Windows, Linux, and macOS (via Veldrid)

## Architecture

Based on the DS1ParamEditor architecture:
- **ImGui**: Immediate mode UI framework
- **Veldrid**: Cross-platform graphics library (supports D3D11, OpenGL, Vulkan, Metal)
- **SoulsFormats**: FromSoftware file format library

### Project Structure

```
DS3GPE/
├── EditorState.cs       - Central state management
├── Program.cs           - Application entry point
├── MainWindow.cs        - Main UI layout
├── GparamViewer.cs      - GPARAM field viewer/editor
├── ImGuiController.cs   - ImGui rendering controller
└── Shaders/             - ImGui shaders for all backends
```

## Building

Requirements:
- .NET 9.0 SDK
- Visual Studio 2022 or Rider

```bash
cd DS3GPE
dotnet restore
dotnet build
```

## Usage

1. **Open File**: 
   - Use Recent Files on welcome screen for quick access
   - Or File → Open GPARAM... / Open Directory...
2. **Select Param**: Click on a param in the left panel
3. **Edit Values**: Expand fields and modify values using sliders, inputs, or color pickers
4. **Save**: File → Save (Ctrl+S)
5. **Connect to Game** (optional):
   - Process → Connect to Game
   - Process → Scan Current GPARAM (Ctrl+F)
   - Edit values in real-time in game memory

See [QUICKSTART.md](QUICKSTART.md) for detailed instructions.

## GPARAM Format

GPARAM files are graphics configuration files used in Dark Souls 2, 3, and Elden Ring. They contain:
- **Params**: Named groups of fields
- **Fields**: Named properties with typed values
- **Values**: Individual data entries with IDs

Common GPARAM files in DS3:
- `default_LightBank.gparam` - Lighting configuration
- `default_DrawParam.gparam` - Draw parameters
- `default_FogParam.gparam` - Fog settings
- Various `.fltparam` files - Filter parameters

## Credits

- **SoulsFormats** by TKGP - File format library
- **ImGui.NET** - C# bindings for Dear ImGui
- **Veldrid** - Cross-platform graphics library
- Architecture inspired by **DS1ParamEditor**

## License

MIT License - See LICENSE file for details
