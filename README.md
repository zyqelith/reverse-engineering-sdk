# SDK Dump Analysis

This directory contains a reverse engineering SDK dump featuring IDA Pro 9.0 with Hex-Rays Decompiler SDK, along with analyzed binary libraries and reverse engineering tools.

## License Summary

### IDA Pro / Hex-Rays (Main SDK)
**License Type:** Proprietary EULA (End User License Agreement)
- **Owner:** Hex Rays SA (Rue Rennequin-Sualem 34, 4000 Liège, Belgium)
- **License Categories:** Demo, Educational, Free, Per Named User, Per Fixed Computer, Floating, Teams
- **Key Restrictions:**
  - Non-transferable, non-sublicensable, revocable
  - No reverse engineering, decompilation, or source code extraction
  - No distribution, sharing, or sublicensing
  - No use in competitive products or MSP/PaaS offerings
  - Export controls apply (embargoed nations: Iran, Syria, Sudan, Cuba, North Korea)
  - Sanctions compliance required (UN, EU, US OFAC lists)
- **Warranty:** Provided "as is" without any express or implied warranty
- **Liability:** Limited to compensation paid; no consequential damages
- **Governing Law:** Belgium; jurisdiction in Liège district courts

### Ghidra Patterns (cfg/ghidra_patterns/)
**License:** Apache License 2.0
- Permissive open-source license
- Allows reproduction, modification, distribution
- Requires license copy and attribution notices
- Patent grant included
- "AS IS" warranty disclaimer

### Python Examples & IDAPython
**License:** Proprietary (part of IDA Pro EULA)
- Examples provided for educational/reference use within licensed IDA Pro
- Not independently redistributable

## Directory Structure

```
sdk dump/
├── IDA Professional 9.0/           # Full IDA Pro 9.0 installation with SDK
│   └── IDA Professional 9.0/
│       ├── cfg/                    # Control flow graph patterns
│       │   └── ghidra_patterns/    # Ghidra decompiler patterns (Apache 2.0)
│       ├── dbgsrv/                 # Debugger server components
│       ├── hvui_themes/            # UI themes
│       ├── idalib/                 # IDA as library (C++ & Python SDK)
│       │   ├── examples/           # C++ SDK examples
│       │   └── python/             # Python module for IDA library
│       ├── idc/                    # IDC scripting language
│       ├── ids/                    # IDA server components
│       ├── loaders/                # File format loaders
│       ├── plugins/                # Plugin directory
│       │   └── hexrays_sdk/        # Hex-Rays Decompiler SDK
│       │       ├── include/        # hexrays.hpp header
│       │       ├── plugins/        # Sample plugins (vds1-vds20)
│       │       └── verifier/       # Ctree/microcode verifiers
│       ├── procs/                  # Processor modules
│       ├── python/                 # IDAPython 3.x
│       │   ├── 3/                  # Python 3 runtime & PyQt5
│       │   └── examples/           # IDAPython examples
│       ├── sig/                    # FLIRT signatures
│       ├── themes/                 # UI themes
│       └── til/                    # Type libraries
├── libs/                           # Binary libraries
│   ├── libanogs.so                 # Anti-cheat library (Android)
│   ├── libanogs.so.rar             # Compressed version
│   └── libSepaxYt.so               # Target library for analysis
├── so_analysis_libanogs/           # Static analysis output for libanogs
│   ├── decomp/                     # Decompiled C code
│   ├── anti_cheat_detection_values.md
│   ├── ban_key_decomp_annot.txt
│   └── ... (various analysis artifacts)
├── so_dump_libSepaxYt/             # Dump analysis for libSepaxYt
│   ├── exports.txt                 # Exported functions
│   ├── strings_all.txt             # All strings
│   ├── disasm_custom.txt           # Custom disassembly
│   ├── report.md                   # Analysis report
│   └── ...
└── tools/                          # Reverse engineering utilities
    ├── decode_*.py                 # String decoding scripts
    ├── dis_*.py                    # Disassembly helpers
    ├── dump_*.py                   # Function/variable dumpers
    ├── elf_inspect*.py             # ELF analysis tools
    ├── ida_*.py                    # IDA automation scripts
    ├── probe_*.py                  # Memory/probe analysis
    ├── make_dump.py                # Dump generation
    └── *.txt                       # Reference data (strings, disasm)
```

## Key Components

### IDA Pro 9.0 SDK
- **C++ SDK:** Full plugin development headers in `idalib/` and `plugins/hexrays_sdk/include/hexrays.hpp`
- **Python SDK:** `idalib/python/` - installable via `pip install .`; requires activation script
- **Hex-Rays Decompiler SDK:** Single header (`hexrays.hpp`) with 20 sample plugins demonstrating:
  - Ctree manipulation and traversal
  - Microcode generation and optimization
  - Decompiler event hooks
  - Custom optimization rules
  - UI integration (popup menus, graphs)

### Binary Libraries
- **libanogs.so** (~73MB): Android anti-cheat/protection library with heavy obfuscation
- **libSepaxYt.so** (~3.6MB): Target library for reverse engineering analysis

### Analysis Artifacts
- Decompiled pseudocode with annotations
- Anti-cheat detection logic analysis
- Ban key generation/reverse engineering
- String decryption routines
- Control flow analysis
- Export tables and cross-references

### Tools (Python)
- ELF parsing and inspection
- IDA automation (decompilation, xrefs, function dumping)
- String decoding (multiple algorithms)
- Memory region probing
- Custom disassembly helpers
- Tracer and call graph analysis

## Usage Notes

1. **IDA Pro SDK:** Requires valid IDA Pro 9.0+ license. Run `py-activate-idalib.py` to configure Python module.
2. **Hex-Rays SDK:** Copy `hexrays.hpp` to IDA SDK include directory. Compile sample plugins with Visual Studio or compatible compiler.
3. **Python Examples:** Import `ida` as first import in scripts. Examples in `python/examples/` cover analysis, debugging, Hex-Rays, UI, widgets.
4. **Binary Analysis:** Tools in `tools/` designed for use with IDA Pro; some standalone ELF utilities.
5. **Ghidra Patterns:** Apache 2.0 licensed - freely usable for pattern matching in control flow analysis.

## Disclaimer

This SDK dump contains proprietary Hex-Rays/IDA Pro components governed by their EULA. The binary libraries (libanogs.so, libSepaxYt.so) are third-party software subject to their respective licenses. This documentation is for educational and research purposes only. Ensure compliance with all applicable licenses and export controls before use.