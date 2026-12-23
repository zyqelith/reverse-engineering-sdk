# Reverse Engineering SDK Documentation

## Overview

This repository contains a comprehensive reverse engineering software development kit (SDK) dump featuring a professional disassembler/decompiler platform with extended analysis capabilities, binary libraries for research, and automation tooling.

## License Information

### Core Platform SDK
**License Type:** Proprietary End User License Agreement (EULA)
- **License Categories:** Evaluation, Educational, Free, Named User, Fixed Computer, Floating, Team
- **Key Terms:**
  - Limited, non-exclusive, non-transferable, non-sublicensable, revocable license
  - Personal/non-commercial use for evaluation/educational/free tiers
  - Internal business use for commercial tiers
  - Maximum 3 installations per named user license
  - One concurrent use per floating license
  - One designated user per team license

**Restrictions:**
- No distribution, sublicensing, rental, or time-sharing
- No reverse engineering, decompilation, or source code extraction
- No modification, adaptation, or derivative works
- No license restriction circumvention
- No use in managed service provider (MSP) or platform-as-a-service (PaaS) offerings
- No competitive benchmarking or analysis without prior review
- No use violating intellectual property rights or export laws

**Intellectual Property:**
- Software and documentation licensed, not sold
- All rights reserved except expressly granted
- Ownership retained by licensor

**Data Collection:**
- Usage data and feedback may be collected
- License granted for improvement and diagnostic purposes
- Right to review and remove non-compliant data

**Warranty Disclaimer:**
- Provided "as is" without express or implied warranty
- No guarantee of uninterrupted operation, performance, compatibility, or error-free operation

**Liability Limitation:**
- No liability for consequential, special, indirect, or incidental damages
- Aggregate liability limited to compensation paid
- Right to suspend/terminate for non-compliance

**Export Controls:**
- Subject to applicable export laws and sanctions
- Prohibited in embargoed nations
- Sanctions compliance required (UN, EU, US OFAC)
- Indemnification for export violations

**Termination:**
- Immediate termination for suspected violations
- Right to modify, suspend, or terminate at any time
- Obligation to destroy all copies upon termination

**Data Protection:**
- Automatic usage information collection
- Privacy policy compliance required
- Consent to data practices by use

**General:**
- Force majeure clause
- Severability provision
- No waiver by non-enforcement
- Assignment restrictions (licensee cannot assign; licensor may)
- Governing law and jurisdiction specified

### Pattern Library Component
**License:** Apache License 2.0
- Permissive open-source license
- Copyright license: perpetual, worldwide, non-exclusive, no-charge, royalty-free, irrevocable
- Patent license: perpetual, worldwide, non-exclusive, no-charge, royalty-free, irrevocable
- Redistribution permitted with conditions:
  - Include license copy
  - Mark modified files
  - Retain attribution notices
  - Include NOTICE file if present
- Contributions licensed under same terms
- Trademark usage restricted to attribution
- "AS IS" warranty disclaimer
- Liability limitation

### Scripting Examples
**License:** Proprietary (included with core platform)
- Educational/reference use within licensed platform
- Not independently redistributable

## System Architecture

### Core Platform (Version 9.0)
Professional interactive disassembler and decompiler with:
- Multi-architecture support (x86, x64, ARM, AArch64, MIPS, PowerPC, RISC-V, SPARC, SuperH, V850, PA-RISC, m68k, i960, H8, c166, TMS320C6, EBC)
- Graph-based control flow analysis
- Type system with C-style declarations
- Scripting API (native language + Python 3.x)
- Plugin architecture (C++ and Python)
- Debugger integration (local/remote)
- Signature-based function recognition (FLIRT)
- Customizable UI themes

### Decompiler SDK
Programmatic API for decompilation engine:
- **Ctree (Abstract Syntax Tree):** Hierarchical representation of decompiled functions
  - `cfunc_t`: Function container (type, variables, maturity, body)
  - `citem_t`: Base class for statements (`cinsn_t`) and expressions (`cexpr_t`)
  - Tree visitor pattern for traversal/modification
  - Consistency verification (`cfunc_t::verify()`)

- **Microcode:** Low-level intermediate representation
  - `mba_t`: Microcode container with basic blocks
  - `mblock_t`: Basic block (type, serial, instructions, CFG links)
  - `minsn_t`: Instruction (opcode, 3 operands, address, properties)
  - Use/def lists for data flow analysis
  - Modification APIs (insert/remove/modify)
  - Verification (`mba_t::verify()`)

- **Extension Points:**
  - Decompilation event hooks
  - Custom optimization rules (instruction, inter-block, microcode)
  - Popup menu integration
  - Cursor-to-ctree mapping
  - User-defined call simplification
  - Graph generation
  - Dynamic comment injection

- **Sample Plugins (20):** Demonstrating initialization, event hooking, ctree modification, menu integration, data dumping, graph generation, output formatting, iterator usage, call simplification, microcode generation, optimization rules, register analysis, offset selection, value specification, dynamic comments

### Platform-as-Library (idalib)
Embeddable library for programmatic access:
- **C++ API:** `idalib.hpp` header with full functionality
- **Python Module:** Installable package (`pip install .` from `idalib/python/`)
  - Activation script required (`py-activate-idalib.py`)
  - Import `ida` as first import in scripts
  - Access to existing Python APIs

### Scripting Environment (Python 3.x)
- Runtime selection utility (`idapyswitch`)
- PyQt5 bindings for GUI development
- Example categories: analysis, core, conversion, debugging, decompiler, database hooks, processor hooks, merging, UI, widgets
- Best practices: avoid legacy modules, use explicit imports, maintain test coverage

### Pattern Recognition
Control flow graph patterns for multiple architectures:
- Architecture-specific pattern databases
- Data-driven pattern matching
- Apache 2.0 licensed component

### Binary Analysis Targets

#### Library A (libanogs.so, ~73MB)
Android-native shared library with anti-analysis protections:
- Heavy obfuscation (control flow flattening, string encryption, anti-debug)
- License/entitlement verification logic
- Anti-cheat detection routines
- Ban key generation/validation
- Network protocol handling
- Thread management and synchronization
- Memory protection checks

**Analysis Artifacts:**
- Decompiled C pseudocode with annotations
- Anti-cheat detection value mapping
- Ban key algorithm reverse engineering
- String decryption routines
- Cross-reference mappings
- Function caller analysis
- Memory region probes
- Dispatcher routine analysis
- Singleton pattern identification
- Initialization array tracing

#### Library B (libSepaxYt.so, ~3.6MB)
Target library for reverse engineering study:
- Export table enumeration
- String extraction (all + custom)
- Custom disassembly views
- Analysis report with findings

## Automation Toolkit

### ELF Inspection Utilities
- Header parsing and validation
- Section/header analysis
- Symbol table extraction
- Relocation processing
- Dynamic linking analysis
- Note segment examination

### Disassembly Helpers
- Function enumeration and dumping
- Range-based disassembly
- Instruction probing
- Cross-reference tracing
- Caller/callee analysis
- Control flow graph extraction

### String Decoding
- Multiple algorithm implementations
- Tracer-assisted decryption
- Batch processing capabilities
- Custom algorithm support

### Memory Analysis
- Region probing
- Data section inspection
- Relro/got analysis
- Thread entry tracing
- Dispatcher routine identification
- Singleton pattern detection

### Platform Automation
- Decompilation batch processing
- Function dumping
- Cross-reference extraction
- Database querying
- Script orchestration

### Build/Generation
- Dump generation pipeline
- Report compilation
- Data aggregation

## Directory Structure

```
.
├── platform/                 # Core platform installation
│   ├── bin/                  # Executables
│   ├── cfg/                  # Control flow patterns
│   │   └── patterns/         # Architecture-specific patterns (Apache 2.0)
│   ├── dbgsrv/               # Debugger server
│   ├── themes/               # UI themes
│   ├── idalib/               # Embeddable library
│   │   ├── include/          # C++ headers
│   │   ├── examples/         # C++ samples
│   │   └── python/           # Python package
│   ├── plugins/              # Plugin directory
│   │   └── decompiler_sdk/   # Decompiler SDK
│   │       ├── include/      # Single header (decompiler.hpp)
│   │       ├── samples/      # 20 sample plugins
│   │       └── verifiers/    # Consistency checkers
│   ├── loaders/              # Format loaders
│   ├── procs/                # Processor modules
│   ├── python/               # Scripting runtime
│   │   ├── runtime/          # Python 3.x + PyQt5
│   │   └── examples/         # Categorized examples
│   ├── sig/                  # Function signatures
│   └── til/                  # Type libraries
├── libraries/                # Binary targets
│   ├── lib_anogs.so          # Anti-analysis library
│   └── lib_sepaxyt.so        # Study target
├── analysis/                 # Static analysis output
│   ├── lib_anogs/            # Library A analysis
│   │   ├── decompiled/       # Pseudocode
│   │   ├── annotations/      # Annotated listings
│   │   ├── mappings/         # Value/key mappings
│   │   └── reports/          # Analysis documents
│   └── lib_sepaxyt/          # Library B analysis
│       ├── exports/          # Export tables
│       ├── strings/          # String extractions
│       ├── disassembly/      # Custom views
│       └── reports/          # Findings
├── tools/                    # Automation utilities
│   ├── elf/                  # ELF inspection
│   ├── disasm/               # Disassembly helpers
│   ├── strings/              # String decoding
│   ├── memory/               # Memory analysis
│   ├── platform/             # Platform automation
│   └── build/                # Generation scripts
└── docs/                     # This documentation
```

## Getting Started

### Prerequisites
- Licensed core platform (version 9.0+)
- C++ compiler (Visual Studio / GCC / Clang)
- Python 3.8+ (for scripting)
- Git (for version control)

### Platform SDK Setup
1. Install core platform and accept license terms
2. For C++ development: reference `idalib/include/idalib.hpp`
3. For Python: `cd idalib/python && pip install .`
4. Run activation: `python /path/to/platform/py-activate-idalib.py`
5. Import `ida` as first statement in scripts

### Decompiler SDK Setup
1. Copy `decompiler_sdk/include/decompiler.hpp` to platform SDK include directory
2. Copy sample plugins to platform SDK plugins directory
3. Compile with platform SDK build system
4. Naming convention: prefix plugins with `decompiler_` for load order

### Library Analysis
1. Load target library in platform
2. Run analysis scripts from `tools/` directory
3. Reference `analysis/` artifacts for guidance
4. Use `tools/elf/` for standalone ELF inspection

### Pattern Library
- Apache 2.0 licensed - freely usable
- Located in `platform/cfg/patterns/`
- Architecture-organized pattern databases

## Development Guidelines

### Plugin Development
- Use `decompiler_` prefix for decompiler plugins
- Implement `init()`/`term()`/`run()` entry points
- Hook events via `install_hexrays_callback()`
- Use visitor classes for ctree/microcode traversal
- Call `verify()` after modifications
- Handle maturity levels appropriately

### Scripting Best Practices
- Import `ida` first
- Use explicit module imports (`ida_funcs`, `ida_hexrays`, etc.)
- Avoid legacy compatibility modules
- Write testable, documented examples
- Follow existing example patterns

### Binary Analysis
- Document obfuscation techniques encountered
- Annotate decompilation with findings
- Cross-reference with dynamic analysis when possible
- Maintain reproducibility in scripts

## Compliance Notes

- Core platform: Proprietary EULA - verify license tier before use
- Pattern library: Apache 2.0 - include license and notices in derivatives
- Scripting examples: Proprietary - platform license required
- Binary libraries: Third-party - verify original licenses
- Export controls: Applicable to all components
- No redistribution of proprietary components without authorization

## Contributing

This is a documentation-only repository for a private SDK dump. For upstream contributions:
- Platform: Vendor support channels
- Pattern library: Upstream project (Apache 2.0)
- Tooling: Reference implementations only

## Version History

- **9.0**: Current platform version with decompiler SDK
- Pattern library: Architecture-expanded from upstream
- Analysis artifacts: Ongoing research output

## Support

- Platform: Vendor support portal (license required)
- Pattern library: Upstream issue tracker
- Tooling: Reference implementations - no warranty
- Analysis: Research artifacts - verification recommended

---

*This documentation describes a reverse engineering SDK dump for educational and research purposes. All proprietary components subject to their respective licenses. Ensure compliance before use.*