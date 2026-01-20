# Quick Start Guide

Get up and running with RustChain in under 5 minutes.

## Prerequisites

- **Rust 1.70+** - [Install Rust](https://rustup.rs/)
- **Git** - [Install Git](https://git-scm.com/)
- **Ollama** (optional) - [Install Ollama](https://ollama.ai) for LLM features

## Installation

```bash
# Clone the repository
git clone https://github.com/Michael-A-Kuykendall/rustchain-community.git
cd rustchain-community

# Build with all features
cargo build --release --all-features

# Verify installation
./target/release/rustchain --version
```

## Your First Mission

RustChain uses YAML to define mission workflows:

```bash
# Run the hello world mission
cargo run -- run examples/hello_world.yaml
```

This demonstrates RustChain's core execution model:
1. Parse YAML mission definition
2. Build dependency DAG
3. Execute steps (parallel where possible)
4. Return structured results

## LLM Integration (Optional)

If you want AI-powered workflows:

```bash
# 1. Start Ollama (in one terminal)
ollama serve

# 2. Pull a model (in another terminal)
ollama pull phi3

# 3. Run an LLM-enabled mission
cargo run --features llm -- run examples/llm_demo.yaml
```

## Essential Commands

```bash
# Execute a mission
rustchain run path/to/mission.yaml

# Validate a mission without running
rustchain validate path/to/mission.yaml

# List available tools
rustchain tools list

# Show feature status
rustchain features summary
```

## Mission File Structure

```yaml
name: my_mission
description: What this mission does
steps:
  - id: step_1
    action: shell
    command: echo "Hello"
    
  - id: step_2
    action: file_write
    path: output.txt
    content: "Result: {step_1.output}"
    depends_on: [step_1]  # DAG dependency
```

## Next Steps

- **[Performance Benchmarks](./Performance-Benchmarks)** - Why 150x more consistent
- **[API Reference](./API-Reference)** - Full library API docs
- **[Examples](https://github.com/Michael-A-Kuykendall/rustchain-community/tree/main/examples)** - More mission examples
- **[CLI Reference](https://github.com/Michael-A-Kuykendall/rustchain-community/blob/main/docs/cli-reference.md)** - Complete command docs

## Why RustChain?

| Python Frameworks | RustChain |
|-------------------|-----------|
| GC pauses cause latency spikes | Zero GC - deterministic timing |
| GIL limits parallelism | True multi-core execution |
| Runtime type errors | Compile-time memory safety |
| Virtual env dependency hell | Single binary deployment |
