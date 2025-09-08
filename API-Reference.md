# 📖 RustChain API Reference

Comprehensive developer documentation for the RustChain Community Edition API.

## Core Modules

### Mission System

#### Mission Structure
```yaml
name: "Mission Name"
description: "Mission description"
version: "1.0"
steps:
  - id: "step_id"
    step_type: "llm" | "agent" | "chain" | "tool" | "create_file" | "http"
    parameters:
      # Step-specific parameters
    depends_on: ["previous_step"]
```

#### Step Types

##### LLM Step
Execute direct LLM calls for text generation.

```yaml
step_type: "llm"
parameters:
  provider: "ollama" | "openai" | "anthropic"
  model: "llama3.2:1b"
  prompt: "Your prompt here"
  temperature: 0.1
  max_tokens: 1000
```

##### Agent Step  
Autonomous reasoning with ReAct pattern.

```yaml
step_type: "agent"
parameters:
  name: "AnalystAgent"
  objective: "Analyze the provided data"
  max_iterations: 10
  tools: ["file_read", "web_search"]
```

##### Chain Step
Sequential workflow execution.

```yaml
step_type: "chain"
parameters:
  type: "sequential"
  steps:
    - name: "data_collection"
      action: "gather_data"
    - name: "analysis" 
      action: "analyze_results"
```

##### Tool Step
Execute built-in or custom tools.

```yaml
step_type: "tool"
parameters:
  tool: "file_create"
  arguments:
    path: "/tmp/output.txt"
    content: "Generated content"
```

##### HTTP Step
Make REST API calls.

```yaml
step_type: "http"
parameters:
  method: "POST"
  url: "https://api.example.com/data"
  headers:
    Authorization: "Bearer token"
  body: '{"data": "value"}'
```

##### Create File Step
Create files with content.

```yaml
step_type: "create_file"
parameters:
  path: "output/result.md"
  content: "File content here"
  encoding: "utf-8"
```

## CLI API

### Main Commands

#### Mission Execution
```bash
# Execute mission
rustchain run <mission_file>

# Validate mission syntax
rustchain mission validate <mission_file>

# Dry run (no execution)
rustchain mission dry-run <mission_file>
```

#### Feature Management
```bash
# List available features
rustchain features list

# Show feature status
rustchain features status

# Enable/disable features
rustchain features enable llm
rustchain features disable tools
```

#### Configuration
```bash
# Initialize configuration
rustchain config init

# Show current config
rustchain config show

# Set configuration values
rustchain config set key=value
```

#### Security & Audit
```bash
# Generate audit report
rustchain audit report

# Security validation
rustchain safety validate <mission_file>

# Policy management
rustchain policy list
rustchain policy check <mission_file>
```

## Rust API

### Core Types

#### RuntimeContext
```rust
use rustchain::core::RuntimeContext;

let context = RuntimeContext::new().await?;
context.execute_mission("mission.yaml").await?;
```

#### Mission
```rust
use rustchain::engine::Mission;

let mission = Mission::load("mission.yaml").await?;
let result = mission.execute(&context).await?;
```

#### Agent
```rust
use rustchain::core::agent::Agent;

let agent = Agent::new("AnalystAgent")
    .with_objective("Analyze data")
    .with_max_iterations(10)
    .build()?;

let result = agent.execute(&context).await?;
```

### Tool Development

#### Custom Tool Interface
```rust
use rustchain::tools::{Tool, ToolResult, ToolError};
use async_trait::async_trait;

pub struct CustomTool;

#[async_trait]
impl Tool for CustomTool {
    fn name(&self) -> &str { "custom_tool" }
    fn description(&self) -> &str { "Custom tool description" }
    
    async fn execute(&self, args: serde_json::Value) -> Result<ToolResult, ToolError> {
        // Tool implementation
        Ok(ToolResult::success("Tool executed successfully"))
    }
}
```

#### Tool Registration
```rust
use rustchain::tools::ToolRegistry;

let mut registry = ToolRegistry::new();
registry.register(Box::new(CustomTool))?;
```

### Memory System

#### Memory Store
```rust
use rustchain::memory::{MemoryStore, MemoryItem};

let store = MemoryStore::new();
store.store("key", "value", Some(3600)).await?; // 1 hour TTL
let value = store.retrieve("key").await?;
```

#### Conversation Memory
```rust
use rustchain::memory::ConversationMemory;

let memory = ConversationMemory::new();
memory.add_message("user", "Hello").await?;
memory.add_message("assistant", "Hi there!").await?;
let history = memory.get_history(10).await?;
```

## Error Handling

### Error Types
```rust
use rustchain::core::{
    ConfigError,
    LlmError, 
    MemoryError,
    ToolError,
    ExecutionError,
    SchemaError
};
```

### Result Pattern
```rust
use rustchain::core::Result;

fn example_function() -> Result<String> {
    Ok("Success".to_string())
}
```

## Configuration

### Configuration File
```yaml
# rustchain.yaml
version: "1.0"
features:
  llm: true
  tools: true
  agent: true

providers:
  ollama:
    url: "http://localhost:11434"
    default_model: "llama3.2:1b"
  
security:
  policy_enforcement: true
  audit_enabled: true

memory:
  type: "sqlite"
  path: "./rustchain_memory.db"
```

### Environment Variables
```bash
RUST_LOG=debug                    # Logging level
RUSTCHAIN_CONFIG=./config.yaml    # Config file path
OLLAMA_URL=http://localhost:11434  # Ollama endpoint
```

## Examples

### Simple Mission Execution
```rust
use rustchain::core::RuntimeContext;

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let context = RuntimeContext::new().await?;
    context.execute_mission("examples/01_hello_world_mission.yaml").await?;
    Ok(())
}
```

### Custom Agent
```rust
use rustchain::core::{RuntimeContext, agent::Agent};

#[tokio::main] 
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let context = RuntimeContext::new().await?;
    
    let agent = Agent::new("DataAnalyst")
        .with_objective("Analyze sales data and provide insights")
        .with_tools(vec!["file_read", "csv_analyze", "chart_create"])
        .build()?;
    
    let result = agent.execute(&context).await?;
    println!("Analysis result: {}", result);
    
    Ok(())
}
```

## Enterprise Features

### Security API
```rust
use rustchain::security::{PolicyEngine, SecurityValidator};

let policy = PolicyEngine::new();
policy.validate_mission("mission.yaml").await?;

let validator = SecurityValidator::new();
let risk_score = validator.assess_risk("mission.yaml").await?;
```

### Compliance API
```rust
use rustchain::compliance::{ComplianceEngine, StandardType};

let engine = ComplianceEngine::new();
let report = engine.generate_report(StandardType::SOX).await?;
```

For more examples, see the [examples](https://github.com/Michael-A-Kuykendall/rustchain-community/tree/main/examples) directory in the repository.