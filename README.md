Tools for LM Studio / `llmster`
===============================

A command-line wrapper for [`lms` CLI tool](https://lmstudio.ai/docs/developer/core/headless) of the `llmster` (the core engine of [LM Studio](https://lmstudio.ai/), headless mode).

This project provides a convenient Bash interface (`llmster`) and optional web management application to control headless LM Studio instances on Linux systems.


Table of Contents
-----------------

- [Features](#features)
- [Installation](#installation)
- [Configuration](#configuration)
- [Usage Examples](#usage-examples)
- [Commands Reference](#commands-reference)
- [Troubleshooting](#troubleshooting)


Features
--------

- **Headless Server Mode**: Run LM Studio without GUI, perfect for server deployments
- **Model Management**: Download, load, and unload AI models easily
- **Configuration Flexibility**: Use `.env` style config files or CLI arguments
- **Multi-Location Config Support**: Automatically searches `./.llmster`, `~/.config/llmster`, `~/.llmster`, `/etc/llmster`
- **Server Control**: Start, stop, restart the LM Studio server
- **Status Monitoring**: Check server status and loaded models
- **Web Management** (optional): Remote management interface via `src` web application


Installation
------------

### Prerequisites

1. Install LM Studio and ensure the `lms` CLI command is available:

```bash
# On Ubuntu/Debian
curl -fsSL https://lmstudio.ai/install.sh | bash

# Verify installation
command -v lms && echo "lms is installed"
```

2. Add `llmster` to your PATH (if not already in bin directory):

```bash
export PATH="/path/to/llmster/bin:$PATH"
source /etc/profile.d/llmster.sh  # Or create this file
```


Configuration
-------------

### Configuration Files

The configuration uses a simple `.env` format with the following variables:

| Variable       | Default     | Description                                  |
|----------------|-------------|----------------------------------------------|
| `BIND`         | `0.0.0.0`   | Server binding address                       |
| `PORT`         | `1234`      | Server port                                 |
| `MODEL`        | (none)      | Default model to load                        |
| `CTXL`/`CTXL`  | `32768`     | Context length for models                    |

### Config File Locations

The script searches for configuration in the following locations (highest priority first):

1. `./.llmster` - Current directory
2. `~/.config/llmster` - User config directory
3. `~/.llmster` - Home directory
4. `/etc/llmster` - System-wide config

### Example Configuration

```bash
# ./src/config/.llmster
BIND=0.0.0.0
PORT=1234
MODEL="devstral-small-2-24b-instruct-2512"
CTXL=32768
```


Usage Examples
--------------

### Basic Operations

#### Check server status
```bash
llmster status
```

#### Start the server with default settings
```bash
llmster start
```

#### Start server on specific port and address
```bash
llmster start --bind 127.0.0.1 --port 8080
```

#### Load a model
```bash
# Load using configured/default model
llmster load

# Load specific model with context length
llmster load --model "gpt-3.5-turbo" --ctxl 4096

# Load model from config file
llmster load --config /path/to/.llmster
```

#### Unload all models
```bash
llmster unload
```

#### Stop the server
```bash
llmster stop
```

#### Restart the server
```bash
llmster restart

# Restart with new configuration
llmster restart --model "new-model-name" --port 9000
```

#### List installed models
```bash
llmster list
```

#### Download and install a model
```bash
# Download a specific model
llmster get "TheBloke/gpt2-354M/gpt2-354M-GGUF/gpt2-354M-Q4_K_M.gguf"

# Download with tags (using lms get command directly)
llmster get --tag "smollm" --format "gguf"
```

### Configuration via Environment Variables

```bash
# Override config with environment variables
export LLMSTER_BIND="127.0.0.1"
export LLMSTER_PORT="8080"
export LLMSTER_MODEL="your-model-name"
llmster start
```

### Configuration File with Custom Settings

Create `./.llmster`:

```bash
BIND=0.0.0.0
PORT=1234
MODEL="devstral-small-2-24b-instruct-2512"
CTXL=32768
```

Then start with:

```bash
llmster start --config ./.llmster
```

### Using Short Options

```bash
# Short forms available
llmster start --bind 127.0.0.1 --port 1234 --model "my-model" --ctxl 8192
llmster load -m "my-model" --ctxl 4096
```


Commands Reference
------------------

### Available Commands

| Command   | Description                                         | Options                                  |
|-----------|-----------------------------------------------------|------------------------------------------|
| `start`   | Start the LM Studio server                          | `--bind`, `--port`, `--model`, `--config` |
| `stop`    | Stop the LM Studio server                           |                                        |
| `restart` | Restart the server (unload + start)                 | All options from start                   |
| `load`    | Load a model into memory                            | `--model`, `--ctxl`, `--config`          |
| `unload`  | Unload all currently loaded models                  |                                        |
| `list`    | List locally installed models                       |                                        |
| `get`     | Download and install a model                        | All options supported by `lms get`       |
| `status`  | Check server status                                 |                                        |

### Option Details

- `--bind <address>`: IP address to bind (default: 0.0.0.0)
- `--port <number>`: Port number (default: 1234)
- `--model <name>`: Model identifier/name to load or download
- `--ctxl <number>`: Context length, alias `--context-length` (default: 32768)
- `--config <path>`: Path to configuration file


Troubleshooting
---------------

### Common Issues

**Issue**: "Model not found"
```bash
# Solution: Download the model first
llmster get "model-name"
llmster load
```

**Issue**: "Server already running on different port"
```bash
# Stop and restart with correct port
llmster stop
llmster start --port 1234
```

**Issue**: "Permission denied"
```bash
# Check if port is in use
sudo lsof -i :1234

# Use different port or bind to localhost
llmster start --bind 127.0.0.1 --port 1234
```

**Issue**: Configuration not being read
```bash
# Verify config file location and content
cat ./.llmster

# Explicitly specify config path
llmster start --config /path/to/.llmster
```


Disclaimer & Trademarks
-----------------------

This is an independent, unofficial third-party utility created to assist with configuring, running, and managing `llmster`. It is **not** affiliated with, endorsed by, sponsored by, or officially connected to Element Labs, Inc. or LM Studio.

"LM Studio", "llmster", and related logos or product names are trademarks or service marks of **Element Labs, Inc.** (or their respective owners). Any use of these names in this repository is strictly for identification and compatibility purposes only (nominative fair use) and does not imply ownership, endorsement, or commercial use of those marks.


License
-------

This project is licensed under the MIT License. See the [LICENSE](./LICENSE) file for details.


Additional Resources
--------------------

- [LM Studio Documentation](https://lmstudio.ai/docs/)
- [Headless Mode Guide](https://lmstudio.ai/docs/developer/core/headless)
- [GGUF Model Format](https://github.com/ggerganov/ggml/blob/master/docs/gguf.md)

