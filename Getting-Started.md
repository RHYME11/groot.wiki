# Getting Started

Groot is built with CMake and CERN ROOT. The most important prerequisite is a working ROOT environment before running CMake.

## Contents

- [Requirements](#requirements)
- [CERN ROOT setup](#cern-root-setup)
- [Compile](#compile)
- [Run](#run)
- [Command line options](#command-line-options)
- [Supported inputs](#supported-inputs)
- [Runtime configuration](#runtime-configuration)

## Requirements

| Requirement | Purpose |
| --- | --- |
| CMake | Configures and generates the build system. |
| C++ compiler | Builds the Groot executable and libraries. |
| CERN ROOT | Provides ROOT headers, libraries, dictionaries, canvases, histograms, and CMake package files. |

## CERN ROOT Setup

Load ROOT before configuring Groot:

```bash
source /path/to/root/bin/thisroot.sh
```

This should make `root-config`, ROOT headers, ROOT libraries, and ROOT CMake package files available in the shell.

If CMake cannot find ROOT automatically, pass the ROOT prefix explicitly:

```bash
cmake -S . -B build -DCMAKE_PREFIX_PATH="$(root-config --prefix)"
```

## Compile

From the project root:

```bash
source /path/to/root/bin/thisroot.sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j
```

The executable is created at:

```bash
build/bin/groot
```

## Run

Common commands:

```bash
./build/bin/groot
./build/bin/groot -g
./build/bin/groot -g file.root
./build/bin/groot -g spectrum.txt3
./build/bin/groot calibration.cal file.root
./build/bin/groot -g ws://host:port/path
```

## Command Line Options

| Option | Function |
| --- | --- |
| `-h`, `--help`, `-?` | Print command line help. |
| `-g`, `--gui` | Start the Histomatic GUI. |
| `-v`, `--version` | Print version information. The current code prints `version not available.` |

## Supported Inputs

| Input | Current startup behavior |
| --- | --- |
| `.root` | Open as a ROOT file. In GUI mode, add it to the Histomatic tree. |
| `.txt3` | Read as a 1D histogram. In GUI mode, wrap it in an in-memory ROOT file and add it to the tree. |
| `.cal` | Load calibration coefficients. |
| `.cuts` | Recognized as a file type, but no full startup action is currently implemented. |
| `.c`, `.C`, `.c+`, `.C+`, `.c++`, `.C++` | Recognized as ROOT macro file types, but no full startup action is currently implemented. |
| `http://...`, `ws://...` | Start a live connection and receive snapshot updates. |

## Runtime Configuration

No special ROOT macro is required to launch Groot. Normal CERN ROOT setup through `thisroot.sh`, or an equivalent environment, is sufficient.

At startup Groot sets `GSYS` from the executable location, then reads optional configuration from these files:

| File | Purpose |
| --- | --- |
| `$GSYS/.gintrc` | Project or installation defaults. |
| `$HOME/.gintrc` | User defaults. |
| `$PWD/.gintrc` | Per-directory overrides. |

Currently used `.gintrc` keys:

| Key | Default | Function |
| --- | --- | --- |
| `Gint.Style` | `kVisibleSpectrum` | ROOT palette used by `gStyle->SetPalette(...)`. |
| `Hists.Stats` | `nemri` | ROOT histogram statistics display option used by `gStyle->SetOptStat(...)`. |
