# Performance Benchmarks

RustChain delivers **predictable, consistent performance** through Rust's zero-cost abstractions and deterministic memory management.

## What Actually Matters: Consistency

At scale, **predictable latency** matters more than raw speed. Here's what our benchmarks show:

| Metric | RustChain | LangChain (Python) | Difference |
|--------|-----------|-------------------|------------|
| **Latency Stdev** | 57ms | 8,591ms | **150x more consistent** |
| **P99 Latency** | 3,702ms | 22,916ms | **6x lower worst-case** |
| **GC Pauses** | Zero | Unpredictable | **Deterministic** |

## Why Rust is More Consistent

### 1. No Garbage Collection
Python's garbage collector runs unpredictably, causing latency spikes during high load. Rust frees memory deterministically when values go out of scope—no surprise pauses.

### 2. No Global Interpreter Lock (GIL)
Python can only execute one thread at a time for CPU-bound work. Rust has true parallelism—all your CPU cores actually work simultaneously.

### 3. Compile-Time Memory Safety
Rust catches memory bugs at compile time. Python catches them in production at 3am. This means:
- No memory leaks
- No null pointer crashes
- No data races

## Benchmark Methodology

Our benchmarks compare equivalent operations:

```
Test Environment:
- Platform: Windows 11, 24 CPU cores
- Backend: Ollama (local LLM)
- Model: phi3

Benchmark Categories:
1. Framework overhead (no LLM) - parsing, orchestration
2. Real LLM calls - single prompt, multi-turn chat
```

Full benchmark code and raw results available in `benchmarks/langchain_comparison/`.

## Running Benchmarks Yourself

```bash
cd benchmarks/langchain_comparison

# RustChain
cargo build --release --bin rustchain-benchmark-v2 --features llm
./target/release/rustchain-benchmark-v2 --backend ollama --model phi3

# LangChain (in your venv)
python langchain_benchmark_v2.py --backend ollama --model phi3

# Generate comparison report
python generate_report.py \
  --langchain langchain_results_ollama.json \
  --rustchain rustchain_results_ollama.json
```

## Technical Advantages

### Memory Efficiency
- **Zero-copy data processing** where possible
- **Predictable allocation patterns** via custom allocators
- **No runtime type overhead** - types erased at compile time

### True Concurrency
- **Tokio async runtime** for non-blocking I/O
- **Rayon parallel iterators** for CPU-bound work
- **Lock-free data structures** where appropriate

### Optimized Compilation
- **LLVM backend** generates optimized machine code
- **Link-time optimization (LTO)** for cross-module inlining
- **Profile-guided optimization** available for production builds
