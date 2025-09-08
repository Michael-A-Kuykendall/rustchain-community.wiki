# 🚀 RustChain Quick Start Guide

Get up and running with RustChain in under 5 minutes!

## Prerequisites

- **Rust 1.70+** ([Install Rust](https://rustup.rs/))
- **Git** ([Install Git](https://git-scm.com/))
- **Ollama** for LLM features ([Install Ollama](https://ollama.ai))

## Installation

```bash
# Clone the repository
git clone https://github.com/Michael-A-Kuykendall/rustchain-community.git
cd rustchain-community

# Production build with core features
cargo build --release --all-features

# Verify installation
./target/release/rustchain --version
./target/release/rustchain features summary
```

## LLM Setup (Required for AI Features)

```bash
# 1. Start Ollama service
ollama serve

# 2. Pull recommended models (in another terminal)
ollama pull llama3.2:1b    # Fast, efficient model
ollama pull llama3.2:3b    # Balanced performance/capability

# 3. Test RustChain LLM integration  
cargo run --features llm -- run examples/01_hello_world_mission.yaml
```

## Your First Mission

```bash
# Run your first RustChain mission
cargo run -- run examples/01_hello_world_mission.yaml
```

This will:
- Create a simple text file
- Execute a basic command
- Demonstrate mission success

## Essential Commands

```bash
# Mission execution (production)
./target/release/rustchain run examples/01_hello_world_mission.yaml

# Development execution with features
cargo run --features "agent,chain,tools,llm" -- run examples/03_ai_agent_reasoning.yaml

# Enterprise security validation
cargo run --features "llm,policy" -- run examples/08_security_validation_workflow.yaml

# Configuration and status
./target/release/rustchain config init
./target/release/rustchain audit report
./target/release/rustchain features status
```

## Next Steps

1. **Try Examples**: Explore [First Mission](First-Mission) for detailed walkthroughs
2. **Learn CLI**: Check out [CLI Usage](CLI-Usage) for complete command reference
3. **Production Deploy**: Follow [Deployment Guide](Deployment-Guide) for production setup
4. **Enterprise Features**: Explore [Security & Compliance](Security-And-Compliance) capabilities

## Performance Validation

Run our benchmark to see RustChain's speed advantages:

```bash
# Windows
./run_performance_demo_fixed.ps1

# Linux/macOS  
./run_benchmark.sh
```

**Expected Results**: 10-100x faster than Python/LangChain alternatives!