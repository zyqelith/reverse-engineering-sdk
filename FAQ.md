# Frequently Asked Questions

## General

### What is this repository?
This repository contains documentation for a reverse engineering software development kit (SDK) dump. It includes analysis of a professional disassembler/decompiler platform, binary libraries for research, and automation tooling - all with proprietary branding removed.

### Is this an official release?
No. This is a documentation-only repository created for educational and research purposes. It does not contain the actual proprietary software binaries, only documentation describing their structure and capabilities.

### What license applies?
- **Documentation (README, DOCUMENTATION, FAQ):** MIT License - freely usable
- **Core Platform SDK:** Proprietary EULA (requires valid license)
- **Pattern Library:** Apache License 2.0
- **Scripting Examples:** Proprietary (covered by platform EULA)
- **Binary Libraries:** Third-party - verify original licenses

### Can I use this commercially?
The documentation itself (MIT) - yes. The underlying platform and proprietary components - only with a valid commercial license from the vendor. The Apache 2.0 pattern library - yes, with attribution.

## Platform SDK

### What version of the platform is documented?
Version 9.0 of a professional interactive disassembler/decompiler platform.

### What architectures are supported?
x86, x64, ARM, AArch64, MIPS, PowerPC, RISC-V, SPARC, SuperH, V850, PA-RISC, m68k, i960, H8, c166, TMS320C6, EBC, and others.

### Do I need the actual platform to use this documentation?
Yes. The documentation describes APIs and workflows that require the licensed platform to execute. The documentation alone cannot perform reverse engineering tasks.

### How do I get the platform?
Through the official vendor (Hex-Rays) with appropriate licensing. Evaluation, educational, and commercial licenses are available.

### What is the decompiler SDK?
A programmatic API for the decompilation engine allowing:
- Ctree (AST) manipulation and traversal
- Microcode generation and optimization
- Custom optimization rules
- Event hooking
- UI integration

### How many sample plugins are included?
20 sample plugins demonstrating various extension points.

### Can I write plugins in Python?
Yes. The platform supports Python 3.x scripting with full API access. Most sample plugins have Python equivalents in the examples directory.

## Binary Libraries

### What are the analyzed libraries?
Two Android-native shared libraries:
- **Library A (~73MB):** Anti-analysis/anti-cheat library with heavy obfuscation
- **Library B (~3.6MB):** Study target for reverse engineering practice

### Are the library binaries included?
No. Only analysis artifacts (decompiled pseudocode, annotations, reports) are documented. The actual binaries are third-party software.

### What analysis is available?
- Decompiled C pseudocode with annotations
- Anti-cheat detection logic mapping
- Ban key algorithm reverse engineering
- String decryption routines
- Cross-reference analysis
- Control flow analysis
- Memory region probes

### Can I reproduce the analysis?
With the platform and the original binaries, the documented scripts and methodologies can reproduce the analysis. Results may vary based on platform version and analysis settings.

## Automation Tooling

### What tools are included?
Python scripts for:
- ELF inspection and parsing
- Disassembly and function analysis
- String decoding (multiple algorithms)
- Memory region analysis
- Platform automation (batch decompilation, cross-references)
- Report generation

### Are tools standalone?
Some ELF utilities are standalone. Platform automation scripts require the licensed platform.

### Can I extend the tools?
Yes. All tools are Python scripts designed for modification and extension.

## Licensing & Compliance

### Can I redistribute the documentation?
Yes, the documentation files (README, DOCUMENTATION, FAQ) are MIT licensed.

### Can I redistribute the platform SDK?
No. The platform SDK is proprietary. Only the vendor can distribute it.

### What about the pattern library?
Apache 2.0 licensed - freely redistributable with license copy and attribution.

### Do export controls apply?
Yes. The platform and analysis of certain binaries may be subject to export controls (Wassenaar Arrangement, US EAR, EU dual-use). Verify compliance before international transfer.

### What sanctions compliance is needed?
UN, EU, and US OFAC sanctions lists. The platform EULA prohibits use by sanctioned entities.

## Technical

### What are the system requirements for the platform?
- Windows/Linux/macOS (platform dependent)
- Licensed platform installation
- C++ compiler for plugin development (Visual Studio, GCC, Clang)
- Python 3.8+ for scripting

### How do I set up the Python SDK?
1. `cd idalib/python && pip install .`
2. Run `python /path/to/platform/py-activate-idalib.py`
3. Import `ida` as first statement in scripts

### How do I compile C++ plugins?
Reference `idalib/include/idalib.hpp` and link against platform SDK. Use vendor-provided build system or CMake with appropriate flags.

### What is the naming convention for decompiler plugins?
Prefix with `decompiler_` to ensure proper load order after the decompiler core.

### How do I verify ctree/microcode modifications?
Call `cfunc_t::verify()` or `mba_t::verify()` after modifications. Use provided verifier source for debugging.

## Troubleshooting

### Python import errors
- Ensure `ida` is imported first
- Run activation script
- Check Python version compatibility (3.8+)
- Verify PyQt5 installation for GUI scripts

### Plugin load failures
- Check `decompiler_` prefix
- Verify SDK version compatibility
- Use `-z20` debug flag for load diagnostics
- Ensure decompiler core is loaded first

### Analysis script failures
- Verify platform version matches script requirements
- Check database state (open/closed)
- Review script dependencies
- Check for API changes between versions

### License activation issues
- Run platform once to accept EULA
- Verify license file location
- Check network connectivity for floating licenses
- Contact vendor support

## Contributing

### Can I contribute to this documentation?
Yes. Submit pull requests for documentation improvements, corrections, or additions.

### Can I contribute analysis of other binaries?
Analysis artifacts for additional binaries can be contributed if they follow the same documentation structure and don't violate licenses.

### What about upstream contributions?
- Platform: Vendor support channels
- Pattern library: Upstream Apache 2.0 project
- Tooling: Reference implementations only

## Support

### Where do I get platform support?
Vendor support portal (requires valid license).

### Pattern library issues?
Upstream project issue tracker.

### Tooling issues?
Reference implementations - no warranty. Community forums may help.

### Analysis verification?
Research artifacts - independent verification recommended.

---

*This FAQ covers the documentation repository only. For platform-specific questions, consult vendor documentation and support channels.*