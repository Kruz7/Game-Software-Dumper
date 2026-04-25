<<<<<<< HEAD
# Game-Software-Dumper
Game - Crack - Dump
=======
# Il2CppDumper

Il2CppDumper is a tool that analyzes Unity IL2CPP applications and generates useful outputs from metadata.

## What it does

- Generates `DummyDll` files (type/method structure without original code).
- Produces scripts/outputs for IDA, Ghidra, and Binary Ninja.
- Creates analysis files such as `il2cpp.h`, `script.json`, and `stringliteral.json`.

## Support

- Unity IL2CPP (roughly Unity 5.3 to 2022.2)
- Formats: ELF/ELF64, Mach-O, PE, NSO, WASM

## Required files

- IL2CPP binary:
  - Windows: usually `GameAssembly.dll`
  - Android: usually `libil2cpp.so`
- Metadata file: `global-metadata.dat`

## Usage

Run the tool, then select the binary file and the `global-metadata.dat` file when prompted.

Command line:

```bash
Il2CppDumper.exe <executable-file> <global-metadata> <output-directory>
```

## Main outputs

- `DummyDll/`: Restored DLL structures
- `ida.py`, `ida_with_struct.py`: IDA scripts
- `ghidra.py`, `ghidra_wasm.py`, `ghidra_with_struct.py`: Ghidra scripts
- `Il2CppBinaryNinja/`: Binary Ninja plugin files
- `il2cpp.h`: Structure information
- `script.json`, `stringliteral.json`

## Configuration

All options are in `config.json`.

Commonly used options:

- `GenerateDummyDll`, `GenerateScript`
- `DumpMethod`, `DumpField`, `DumpProperty`, `DumpAttribute`
- `ForceIl2CppVersion`, `ForceVersion`
- `ForceDump`, `NoRedirectedPointer`

## Common errors

- `Metadata file supplied is not valid metadata file.`
  - The selected metadata file is wrong, or the file is obfuscated.
- `Can't use auto mode to process file, try manual mode.`
  - Auto mode could not detect the file correctly; try manual mode.
- `This file may be protected.`
  - The binary may be protected; try again with a memory dump.

## Note

This tool is not intended for non-IL2CPP applications.
>>>>>>> 9013325 (Initial commit with gitignore)
