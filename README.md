# Neural Node Gamma: Reasoning & Planning (Qwen2.5)

## Overview
Neural Node Gamma is the **Reasoning & Planning** specialist in the Neural Web, powered by **Qwen2.5**. It handles complex reasoning, strategic planning, problem decomposition, and decision-making tasks.

## Capabilities
- **Logical Reasoning**: Multi-step deduction, syllogisms, formal logic
- **Strategic Planning**: Break down complex goals into executable steps
- **Problem Decomposition**: Divide large problems into manageable subproblems
- **Decision Analysis**: Evaluate options, trade-offs, risk assessment
- **Mathematical Reasoning**: Symbolic math, calculations, proofs
- **Code Planning**: Architecture design, system design, algorithm selection
- **Chain-of-Thought**: Explicit reasoning traces for transparency

## Model Configuration
- **Base Model**: Qwen2.5 (qwen2.5:32b, qwen2.5:14b, qwen2.5:7b)
- **Quantization**: Q4_K_M (recommended) / Q8_0
- **Context Window**: 32,768 tokens (Qwen2.5 extended context)
- **Temperature**: 0.2 (focused reasoning)
- **Special Tokens**: `<|im_start|>`, `<|im_end|>` for chat format

## Neural Web Routing
Routes to Gamma when task contains:
- Keywords: `plan`, `strategy`, `reason`, `analyze`, `decide`, `architecture`, `design`, `decompose`
- Intent: `plan`, `reason`, `strategize`, `evaluate`, `architect`, `solve`
- Complexity: High (multi-step, ambiguous, open-ended)

## API Endpoint
```
POST /neural/gamma/complete
{
  "task": "reasoning/planning request",
  "context": "problem context",
  "constraints": ["constraint1", "constraint2"]
}
```

## Integration
- GitHub: `ysm77777/neural-node-gamma`
- Ollama: `qwen2.5:32b` or `qwen2.5:14b`
- Memory: Neural Memory MCP (Qdrant vector store)

## Deployment
```bash
ollama pull qwen2.5:32b
ollama serve
```