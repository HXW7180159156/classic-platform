# Classic Platform Repository

## Project Description

Classic Platform is a fork of the Arctic Core, an open-source AUTOSAR (AUTomotive Open System ARchitecture) embedded platform. This project provides a comprehensive automotive software framework that implements AUTOSAR 3.1 specifications for embedded automotive systems. It supports multiple microcontroller architectures and development boards commonly used in automotive applications.

## File Structure Overview

The repository is organized into several key directories:

- **`arch/`** - Architecture-specific code and drivers for different processor families
- **`boards/`** - Board support packages (BSP) for various development boards and microcontrollers (MPC, STM32, TI, Renesas, etc.)
- **`system/`** - Core AUTOSAR system services and OS implementation
- **`communication/`** - Communication stack including CAN, LIN, Ethernet protocols
- **`diagnostic/`** - Diagnostic services and protocols (UDS, OBD)
- **`drivers/`** - Hardware abstraction layer drivers for peripherals
- **`memory/`** - Memory management services (NvM, Fee, Ea)
- **`safety_security/`** - Safety and security related modules
- **`include/`** - Common header files and API definitions
- **`scripts/`** - Build scripts, toolchain configurations, and utilities
- **`testCommon/`** - Common testing infrastructure and utilities
- **`tools/`** - Development and configuration tools

## Building and Testing

### Build System
The project uses a Make-based build system. To build for a specific board:

```bash
make BOARDDIR=<board_name> BDIR=<module_directories> CROSS_COMPILE=<toolchain_prefix> all
```

Example:
```bash
make BOARDDIR=mpc551xsim BDIR=examples/simple CROSS_COMPILE=/opt/powerpc-eabi/bin/powerpc-eabi- all
```

### Available Commands
- `make help` - Display build help and current configuration
- `make clean` - Clean build artifacts for current board
- `make clean_all` - Remove all generated files across all boards
- `make BOARDDIR=<board> clean` - Clean specific board configuration

### Testing
The `testCommon/` directory contains shared testing infrastructure. Individual modules may have their own test suites that can be built using the same Make system by specifying the appropriate `BDIR` parameter.

## Developer Information

### Supported Architectures
The platform supports multiple processor families including PowerPC (MPC5xxx), ARM (STM32, TI), Renesas (RH850), and others. Each board configuration in the `boards/` directory specifies the target architecture and compiler settings.

### Toolchain Requirements
Different boards require specific cross-compilation toolchains. Check the `build_config.mk` file in each board directory for toolchain requirements and configuration details.

### Getting Started
1. Choose a target board from the `boards/` directory
2. Install the appropriate cross-compilation toolchain
3. Use the build examples in `scripts/build_example.sh` as reference
4. Start with simple examples before moving to complex applications

The project follows AUTOSAR standards, so familiarity with automotive software architecture concepts will be helpful for development.