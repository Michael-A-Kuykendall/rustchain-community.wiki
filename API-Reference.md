# API Reference

RustChain library API documentation for Rust developers.

## Overview

RustChain exposes a layered API:

1. **CLI** (`rustchain` binary) - For users executing missions
2. **Runtime** (`RustChainRuntime`) - High-level facade for library consumers
3. **Engine** (`Mission`, `Step`) - Core mission execution
4. **Tools** (`ToolRegistry`) - Built-in and custom tools

## Getting Started

```rust
use rustchain::runtime::RustChainRuntime;

#[tokio::main]
async fn main() -> anyhow::Result<()> {
    let runtime = RustChainRuntime::new()?;
    let result = runtime.run_mission("examples/hello_world.yaml").await?;
    println!("{:?}", result);
    Ok(())
}
```

## Mission System

### Mission Definition (YAML)

```yaml
name: my_mission
description: What this mission accomplishes
steps:
  - id: step_1
    action: shell
    command: echo "Hello"
    
  - id: step_2
    action: file_write
    path: output.txt
    content: "Result: {step_1.output}"
    depends_on: [step_1]
```

### Step Types

| Action | Description | Key Parameters |
|--------|-------------|----------------|
| `shell` | Execute shell command | `command`, `working_dir` |
| `file_write` | Write content to file | `path`, `content` |
| `file_read` | Read file contents | `path` |
| `llm` | Call LLM provider | `provider`, `model`, `prompt` |
| `http` | HTTP request | `method`, `url`, `body` |

### Variable Substitution

Steps can reference outputs from previous steps:

```yaml
content: "Previous output was: {step_1.output}"
```

### DAG Dependencies

Use `depends_on` to create execution dependencies:

```yaml
steps:
  - id: fetch_data
    action: http
    url: https://api.example.com/data

  - id: process_data
    action: shell
    command: process.sh {fetch_data.output}
    depends_on: [fetch_data]

  - id: save_results
    action: file_write
    path: results.txt
    content: "{process_data.output}"
    depends_on: [process_data]
```

## CLI Commands

```bash
# Execute a mission
rustchain run mission.yaml

# Validate mission syntax
rustchain validate mission.yaml

# List available tools
rustchain tools list

# Show feature status
rustchain features summary

# Initialize config
rustchain config init
```

## Cargo Features

RustChain uses feature flags for optional functionality:

```toml
[dependencies]
rustchain = { version = "0.1", features = ["llm", "tools"] }
```

| Feature | Description |
|---------|-------------|
| `cli` | Binary and CLI commands |
| `llm` | LLM provider integrations |
| `tools` | Built-in tool registry |
| `transpiler` | LangChain YAML conversion |
| `server` | HTTP API server |
| `registry` | Tool registry features |

## Error Handling

RustChain uses `anyhow` for errors. All async operations return `anyhow::Result<T>`.

```rust
use anyhow::Result;

async fn run_mission(path: &str) -> Result<MissionResult> {
    let runtime = RustChainRuntime::new()?;
    runtime.run_mission(path).await
}
```

## Configuration

### Environment Variables

```bash
RUST_LOG=info               # Logging level (trace, debug, info, warn, error)
OLLAMA_HOST=localhost:11434 # Ollama endpoint
```

### rustchain.yaml (Optional)

```yaml
version: "1.0"
providers:
  ollama:
    url: "http://localhost:11434"
    default_model: "phi3"
```

## LLM Integration

Requires `llm` feature:

```yaml
steps:
  - id: generate
    action: llm
    provider: ollama
    model: phi3
    prompt: "Explain {topic} in simple terms"
```

Supported providers:
- **Ollama** - Local LLM serving
- **OpenAI** - GPT models (requires API key)
- **Anthropic** - Claude models (requires API key)

## Source Code

- **[src/runtime/mod.rs](https://github.com/Michael-A-Kuykendall/rustchain-community/blob/main/src/runtime/mod.rs)** - RustChainRuntime facade
- **[src/engine/mod.rs](https://github.com/Michael-A-Kuykendall/rustchain-community/blob/main/src/engine/mod.rs)** - Mission/Step execution
- **[src/tools/mod.rs](https://github.com/Michael-A-Kuykendall/rustchain-community/blob/main/src/tools/mod.rs)** - Tool registry
- **[src/cli/mod.rs](https://github.com/Michael-A-Kuykendall/rustchain-community/blob/main/src/cli/mod.rs)** - CLI entry point
