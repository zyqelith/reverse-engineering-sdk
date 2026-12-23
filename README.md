# Reverse Engineering SDK Documentation

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Documentation](https://img.shields.io/badge/docs-DOCUMENTATION.md-blue.svg)](DOCUMENTATION.md)
[![FAQ](https://img.shields.io/badge/faq-FAQ.md-green.svg)](FAQ.md)

> **De-branded documentation** for a reverse engineering SDK dump featuring a professional disassembler/decompiler platform, binary analysis targets, and automation tooling.

## Overview

This repository contains comprehensive documentation for a reverse engineering software development kit (SDK) dump. It describes the architecture, APIs, and capabilities of a professional interactive disassembler/decompiler platform (version 9.0), along with analysis artifacts for two Android-native binary libraries and a suite of Python automation tools.

**This is documentation only** - no proprietary binaries or licensed software are included.

## Quick Links

| Document | Description |
|----------|-------------|
| [DOCUMENTATION.md](DOCUMENTATION.md) | Complete technical documentation |
| [FAQ.md](FAQ.md) | Frequently asked questions |
| [LICENSE](LICENSE) | MIT License for documentation |

## Platform SDK (Version 9.0)

### Core Capabilities
- **Multi-architecture support:** x86, x64, ARM, AArch64, MIPS, PowerPC, RISC-V, SPARC, SuperH, V850, PA-RISC, m68k, i960, H8, c166, TMS320C6, EBC
- **Graph-based control flow analysis** with pattern recognition
- **Type system** with C-style declarations and FLIRT signatures
- **Dual scripting:** Native IDC + Python 3.x with PyQt5
- **Plugin architecture:** C++ and Python extension points
- **Debugger integration:** Local and remote (GDB, WinDbg, Bochs, etc.)
- **Customizable UI:** Themes, docking, graph visualization

### Decompiler SDK
Programmatic API for the decompilation engine:

| Component | Description |
|-----------|-------------|
| **Ctree (AST)** | Hierarchical function representation with visitor pattern |
| **Microcode** | Low-level IR with basic blocks, use/def lists, data flow |
| **Event Hooks** | Decompilation lifecycle callbacks |
| **Optimization Rules** | Instruction, inter-block, microcode custom rules |
| **UI Integration** | Popup menus, cursor mapping, graph generation |

**20 Sample Plugins** demonstrating: initialization, event hooking, ctree modification, menu integration, data dumping, graph generation, output formatting, iterator usage, call simplification, microcode generation, optimization rules, register analysis, offset selection, value specification, dynamic comments.

### Platform-as-Library (idalib)
Embeddable library for headless programmatic access:
- **C++ API:** Single header (`idalib.hpp`)
- **Python Module:** `pip install .` from `idalib/python/`, requires activation script

### Pattern Library
Control flow graph patterns for all supported architectures (Apache 2.0 licensed).

## Binary Analysis Targets

### Library A: Anti-Analysis Library (~73MB)
Android shared library with heavy protections:
- Control flow flattening, string encryption, anti-debug
- License/entitlement verification
- Anti-cheat detection routines
- Ban key generation/validation
- Network protocol handling

**Analysis Artifacts:** Decompiled pseudocode, detection value mappings, ban key algorithms, string decryption, cross-references, function callers, memory probes, dispatcher analysis.

### Library B: Study Target (~3.6MB)
Reverse engineering practice target:
- Export enumeration, string extraction
- Custom disassembly views
- Analysis report

## Automation Toolkit (Python)

| Category | Tools |
|----------|-------|
| **ELF Inspection** | Header parsing, section analysis, symbols, relocations, dynamic linking |
| **Disassembly** | Function dumping, range disassembly, instruction probing, xref tracing |
| **String Decoding** | Multiple algorithms, tracer-assisted, batch processing |
| **Memory Analysis** | Region probing, data inspection, thread tracing, singleton detection |
| **Platform Automation** | Batch decompilation, cross-reference extraction, database queries |
| **Build/Generation** | Dump pipeline, report compilation |

## License Summary

| Component | License | Notes |
|-----------|---------|-------|
| **Documentation (this repo)** | MIT | Freely usable |
| **Core Platform SDK** | Proprietary EULA | Requires valid license |
| **Decompiler SDK** | Proprietary EULA | Part of platform |
| **Pattern Library** | Apache 2.0 | Freely usable with attribution |
| **Scripting Examples** | Proprietary | Platform license required |
| **Binary Libraries** | Third-party | Verify original licenses |

## Getting Started

### Prerequisites
- Licensed platform (version 9.0+)
- C++ compiler (Visual Studio / GCC / Clang)
- Python 3.8+
- Git

### Platform SDK Setup
```bash
# C++ Development
# Reference: idalib/include/idalib.hpp

# Python Development
cd idalib/python && pip install .
python /path/to/platform/py-activate-idalib.py
# Import 'ida' as first statement in scripts
```

### Decompiler SDK Setup
```bash
# Copy header to platform SDK include directory
cp decompiler_sdk/include/decompiler.hpp /path/to/platform/sdk/include/

# Copy samples to platform plugins directory
cp -r decompiler_sdk/samples/* /path/to/platform/plugins/

# Compile with platform SDK build system
# Naming convention: prefix with 'decompiler_'
```

## Repository Structure

```
.
├── README.md              # This file
├── DOCUMENTATION.md       # Complete technical documentation
├── FAQ.md                 # Frequently asked questions
├── LICENSE                # MIT License
└── (referenced paths are in the original SDK dump)
```

## Compliance

- **Export Controls:** Applicable (Wassenaar, US EAR, EU dual-use)
- **Sanctions:** UN, EU, US OFAC compliance required
- **Redistribution:** Documentation only (MIT). Platform components require vendor authorization.
- **Attribution:** Apache 2.0 pattern library requires license copy and notices.

## Disclaimer

This documentation describes a reverse engineering SDK dump for educational and research purposes. All proprietary components are subject to their respective licenses. The binary libraries are third-party software. Ensure compliance with all applicable licenses, export controls, and sanctions before use. No warranty expressed or implied.

## Support

- **Platform:** Vendor support portal (license required)
- **Pattern Library:** Upstream project tracker
- **Tooling:** Reference implementations - community forums
- **Analysis:** Research artifacts - independent verification recommended

---

*De-branded documentation • MIT Licensed • Educational/Research Purpose*