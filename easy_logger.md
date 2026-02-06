# easy_logger

**easy_logger** is an open-source Python logging library that provides a simplified interface for application logging with colored console output and automatic file logging capabilities. Released in 2026 under the MIT License, it serves as a wrapper around Python's standard `logging` module, designed to reduce boilerplate code and provide sensible defaults for common logging scenarios.

## Infobox

| | |
|---|---|
| **Developer(s)** | aiwonderland |
| **Initial release** | 2026 |
| **Stable release** | 0.1.0 |
| **Repository** | [github.com/aiwonderland/easy_logger](https://github.com/aiwonderland/easy_logger) |
| **Written in** | Python |
| **Operating system** | Cross-platform |
| **Platform** | Python 3.8+ |
| **Type** | Logging library |
| **License** | MIT License |

## Overview

easy_logger addresses the complexity often associated with configuring Python's built-in logging module by providing a single-class interface that automatically configures both console and file handlers. The library emphasizes developer experience through features such as automatic color-coded console output, date-based log file organization, and full type hint support for modern Python development environments.

The library requires no external dependencies beyond Python's standard library, making it lightweight and suitable for projects where minimizing dependencies is important.

## Features

### Colored Console Output

easy_logger implements ANSI color codes to provide visual differentiation between log levels in terminal output:

- **DEBUG**: Cyan (`\033[0;36m`)
- **INFO**: Green (`\033[0;32m`)
- **WARNING**: Yellow (`\033[0;33m`)
- **ERROR**: Red (`\033[0;31m`)
- **CRITICAL**: Purple (`\033[0;35m`)

The library automatically detects terminal color support by checking if the output stream is a TTY (teletypewriter), disabling colors when output is redirected or piped to maintain compatibility with log aggregation systems.

### Automatic File Logging

Log files are automatically created with date-based naming conventions in the format `YYYYMMDD_log.txt` (e.g., `20260206_log.txt`). This approach facilitates log rotation and archival by creating a new file each day. Files are written with UTF-8 encoding and do not contain ANSI color codes, ensuring compatibility with log analysis tools.

### Dual Output System

The library implements simultaneous logging to both console and file destinations through Python's handler system. Console output includes color formatting when supported, while file output maintains plain text format for maximum compatibility.

### Type Safety

Full type hints are provided throughout the codebase, supporting static type checkers such as mypy and enabling enhanced IDE autocomplete functionality. The library is marked with the "Typing :: Typed" classifier in its package metadata.

## Technical Implementation

### Architecture

easy_logger is structured around a single primary class, `EasyLogger`, which encapsulates the configuration of Python's standard `logging.Logger` object. The implementation consists of three main modules:

- **core.py**: Contains the `EasyLogger` class and color formatting logic
- **utils.py**: Provides utility functions for log directory management and filename generation
- **__init__.py**: Package initialization and public API exports

### Color Formatting

The color formatting system is implemented through a custom `ColorFormatter` class that wraps Python's standard `logging.Formatter`. This formatter temporarily modifies the `levelname` attribute of log records to include ANSI escape sequences before formatting, then restores the original value to prevent color codes from propagating to file handlers.

### Handler Configuration

Each `EasyLogger` instance configures two handlers:

1. **StreamHandler**: Outputs to `sys.stdout` with optional color formatting
2. **FileHandler**: Writes to date-stamped files in the configured log directory

The library explicitly clears existing handlers during initialization to prevent duplicate log entries when multiple logger instances are created.

## Usage

### Basic Example

```python
from easy_logger import EasyLogger

logger = EasyLogger()
logger.info("Application started")
logger.warning("Configuration file not found, using defaults")
logger.error("Failed to connect to database")
```

### Advanced Configuration

```python
from easy_logger import EasyLogger
from pathlib import Path

logger = EasyLogger(
    name="my_application",
    level="DEBUG",
    log_dir=Path("./application_logs"),
    enable_colors=True
)
```

## Development Status

As of version 0.1.0, easy_logger is classified as Beta software (Development Status :: 4 - Beta). The library supports Python versions 3.8 through 3.12 and is tested on multiple Python implementations.

### Dependencies

The library has zero runtime dependencies, relying exclusively on Python's standard library modules:
- `logging`: Core logging functionality
- `sys`: Terminal detection and stream handling
- `pathlib`: Cross-platform path manipulation
- `typing`: Type hint support
- `datetime`: Timestamp generation

### Development Tools

Optional development dependencies include:
- pytest (≥7.0.0): Testing framework
- pytest-cov (≥4.0.0): Code coverage analysis
- mypy (≥1.0.0): Static type checking
- black (≥23.0.0): Code formatting
- ruff (≥0.1.0): Linting

## Comparison with Alternatives

Unlike more feature-rich logging libraries such as Loguru or structlog, easy_logger prioritizes simplicity and minimal configuration over advanced features. It does not provide:
- Structured logging (JSON output)
- Log rotation based on file size
- Remote logging handlers
- Asynchronous logging
- Custom serialization

This design philosophy makes easy_logger suitable for small to medium-sized projects, scripts, and applications where the standard library's logging module would require excessive boilerplate configuration.

## License and Distribution

easy_logger is distributed under the MIT License, permitting commercial and private use, modification, and distribution. The library is available through the Python Package Index (PyPI) and can be installed using standard Python package managers.

## See Also

- **logging** – Python's standard library logging module
- **Loguru** – Alternative Python logging library with advanced features
- **structlog** – Structured logging library for Python
- **colorlog** – Library for colored terminal output in Python logging

## References

1. Python Software Foundation. "logging — Logging facility for Python". Python Documentation.
2. aiwonderland. "easy_logger: A simplified Python logging library". GitHub Repository.

## External Links

- [Official Repository](https://github.com/aiwonderland/easy_logger)
- [Issue Tracker](https://github.com/aiwonderland/easy_logger/issues)
- [Python Logging Documentation](https://docs.python.org/3/library/logging.html)

---

**Categories**: Python libraries | Logging | Software development tools | Free software programmed in Python | Cross-platform free software

