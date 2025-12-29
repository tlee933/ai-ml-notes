# AI/ML Learning Roadmap - Master the Fundamentals

**Goal:** Build deep expertise in modern AI/ML techniques
**Timeline:** Learn at your own pace, practice hands-on
**Setup:** Your RX 6700 XT + ROCm (soon: + R9700!)
**Location:** Payson, AZ 🏔️

---

## 🎯 LEARNING TRACKS

### Track 1: Quantization (Making Models Smaller & Faster)
### Track 2: Distillation (Compressing Knowledge)
### Track 3: AI Agents (Autonomous Systems)
### Track 4: MCP (Model Context Protocol)
### Track 5: Prompt Engineering (Getting Best Results)

---

## 📚 TRACK 1: QUANTIZATION

**What it is:** Reducing model precision (FP32 → INT8 → INT4) to save memory and increase speed

**Why you care:**
- Run bigger models on limited VRAM
- Faster inference (especially with R9700's INT4 accelerators!)
- Essential for local AI deployment

### Learning Path:

**Week 1-2: Fundamentals**
```
□ Understand number formats:
  - FP32 (32-bit float) - Full precision
  - FP16 (16-bit float) - Half precision
  - INT8 (8-bit integer) - Quantized
  - INT4 (4-bit integer) - Heavy quantization

□ Why quantization works:
  - Neural nets are surprisingly robust
  - Most weights don't need full precision
  - Inference is more forgiving than training

□ Trade-offs:
  - Memory: 4x-8x reduction
  - Speed: 2x-4x faster
  - Quality: Minimal loss if done right
```

**Week 3-4: Techniques**
```
□ Post-Training Quantization (PTQ):
  - GPTQ (GPT Quantization)
  - AWQ (Activation-aware Weight Quantization)
  - GGUF/GGML (llama.cpp format)

□ Quantization-Aware Training (QAT):
  - Train model knowing it will be quantized
  - Better quality than PTQ
  - More compute intensive

□ Dynamic vs Static quantization
□ Per-channel vs per-tensor quantization
```

**Week 5-6: Hands-On Practice**
```python
# Install tools
pip install transformers bitsandbytes auto-gptq

# Example: Quantize a model to 4-bit
from transformers import AutoModelForCausalLM, AutoTokenizer
from auto_gptq import AutoGPTQForCausalLM, BaseQuantizeConfig

# Load model
model_name = "meta-llama/Llama-2-7b"
model = AutoModelForCausalLM.from_pretrained(
    model_name,
    device_map="cuda:0",  # Your RX 6700 XT
    torch_dtype=torch.float16
)

# Quantize to 4-bit
quantize_config = BaseQuantizeConfig(
    bits=4,
    group_size=128,
    desc_act=False
)

# Apply quantization
quantized_model = AutoGPTQForCausalLM.quantize(
    model,
    quantize_config,
    calibration_dataset
)

# Save quantized model
quantized_model.save_quantized("./llama-2-7b-gptq-4bit")
```

**Projects to Try:**
1. Quantize Llama 2 7B from FP16 to INT4
2. Compare inference speed: FP16 vs INT8 vs INT4
3. Measure perplexity loss at different quantization levels
4. Create GGUF format models for llama.cpp

**Resources:**
- Paper: "GPTQ: Accurate Post-Training Quantization"
- Paper: "AWQ: Activation-aware Weight Quantization"
- GitHub: huggingface/optimum
- Tool: llama.cpp quantization tools

---

## 🧪 TRACK 2: DISTILLATION

**What it is:** Training a small "student" model to mimic a large "teacher" model

**Why you care:**
- Get 80-90% performance at 10% size
- Deploy faster models for production
- Learn how knowledge transfers between models

### Learning Path:

**Week 1-2: Theory**
```
□ Knowledge Distillation basics:
  - Teacher model (large, accurate)
  - Student model (small, fast)
  - Soft targets (probability distributions)
  - Temperature scaling

□ Why it works:
  - Soft labels contain more info than hard labels
  - Student learns the "dark knowledge"
  - Relationships between classes matter

□ Types of distillation:
  - Response-based (output matching)
  - Feature-based (intermediate layers)
  - Relation-based (relationships between samples)
```

**Week 3-4: Techniques**
```
□ Classic distillation (Hinton et al.)
□ DistilBERT approach
□ Task-specific distillation
□ Multi-teacher distillation
□ Self-distillation
```

**Week 5-8: Hands-On Practice**
```python
# Example: Distill GPT-2 Large → GPT-2 Small
import torch
import torch.nn as nn
from transformers import GPT2LMHeadModel, GPT2Tokenizer

# Teacher model (large)
teacher = GPT2LMHeadModel.from_pretrained("gpt2-large")
teacher.eval()
teacher.to("cuda:0")

# Student model (small)
student = GPT2LMHeadModel.from_pretrained("gpt2")
student.train()
student.to("cuda:0")

# Distillation loss
def distillation_loss(student_logits, teacher_logits, labels, temperature=2.0, alpha=0.5):
    """
    Combine cross-entropy with KL divergence
    """
    # Hard label loss
    ce_loss = nn.CrossEntropyLoss()(student_logits, labels)

    # Soft label loss (KL divergence)
    student_soft = nn.functional.log_softmax(student_logits / temperature, dim=-1)
    teacher_soft = nn.functional.softmax(teacher_logits / temperature, dim=-1)
    kl_loss = nn.KLDivLoss(reduction='batchmean')(student_soft, teacher_soft)
    kl_loss = kl_loss * (temperature ** 2)

    # Combined loss
    return alpha * ce_loss + (1 - alpha) * kl_loss

# Training loop
optimizer = torch.optim.AdamW(student.parameters(), lr=5e-5)

for batch in dataloader:
    inputs = batch['input_ids'].to("cuda:0")
    labels = batch['labels'].to("cuda:0")

    # Get teacher predictions (no grad)
    with torch.no_grad():
        teacher_outputs = teacher(inputs)
        teacher_logits = teacher_outputs.logits

    # Get student predictions
    student_outputs = student(inputs)
    student_logits = student_outputs.logits

    # Calculate distillation loss
    loss = distillation_loss(student_logits, teacher_logits, labels)

    # Backward pass
    loss.backward()
    optimizer.step()
    optimizer.zero_grad()
```

**Projects to Try:**
1. Distill GPT-2 Large → GPT-2 Small
2. Distill BERT → TinyBERT
3. Distill your own task-specific model
4. Compare: trained-from-scratch vs distilled
5. Experiment with temperature values

**Advanced Topics:**
- Progressive distillation
- Attention transfer
- Layer-wise distillation
- Cross-architecture distillation

**Resources:**
- Paper: "Distilling the Knowledge in a Neural Network" (Hinton)
- Paper: "DistilBERT, a distilled version of BERT"
- GitHub: huggingface/transformers (distillation examples)

---

## 🤖 TRACK 3: AI AGENTS

**What it is:** Autonomous systems that can use tools, make decisions, and complete tasks

**Why you care:**
- This is the FUTURE of AI applications
- Agents can do complex multi-step tasks
- Foundation for AI assistants, automation

### Learning Path:

**Week 1-2: Agent Fundamentals**
```
□ What makes an agent:
  - Perception (understand environment)
  - Reasoning (plan actions)
  - Action (use tools/execute)
  - Memory (learn from experience)

□ Agent architectures:
  - ReAct (Reasoning + Acting)
  - Plan-and-Execute
  - Reflexion (self-reflection)
  - AutoGPT-style

□ Tool use:
  - Function calling
  - API integration
  - Code execution
  - Web browsing
```

**Week 3-4: Building Simple Agents**
```python
# Example: ReAct agent with tool use
from langchain.agents import Tool, AgentExecutor, create_react_agent
from langchain.llms import LlamaCpp
from langchain.prompts import PromptTemplate

# Define tools the agent can use
tools = [
    Tool(
        name="Calculator",
        func=lambda x: eval(x),
        description="Useful for math calculations. Input should be a math expression."
    ),
    Tool(
        name="Search",
        func=web_search,
        description="Search the web for information. Input should be a search query."
    ),
    Tool(
        name="PythonREPL",
        func=python_repl,
        description="Execute Python code. Input should be valid Python code."
    )
]

# Create ReAct agent
agent = create_react_agent(
    llm=local_llm,  # Your local model
    tools=tools,
    prompt=react_prompt
)

# Execute agent
agent_executor = AgentExecutor(
    agent=agent,
    tools=tools,
    verbose=True,
    max_iterations=5
)

# Run agent on a task
result = agent_executor.invoke({
    "input": "What's the square root of 12345, and then search for information about that number?"
})
```

**Week 5-8: Advanced Agents**
```
□ Multi-agent systems
□ Agent memory (short-term, long-term)
□ Agent collaboration
□ Error handling and recovery
□ Safety and constraints
```

**Projects to Try:**
1. Build a code-writing agent
2. Create a research agent (search + summarize)
3. Multi-step task planner
4. Agent with memory (RAG-based)
5. Agent team (multiple specialized agents)

**Frameworks to Learn:**
- LangChain (most popular)
- AutoGPT (autonomous agent)
- BabyAGI (task-driven agent)
- CrewAI (multi-agent)
- Semantic Kernel (Microsoft)

**Resources:**
- LangChain docs: Agent types
- Paper: "ReAct: Synergizing Reasoning and Acting"
- Paper: "Toolformer: Language Models Can Teach Themselves to Use Tools"

---

## 🔌 TRACK 4: MCP (Model Context Protocol)

**What it is:** Standard protocol for connecting AI models to tools/data sources

**Why you care:**
- Industry standard for AI tool integration
- Claude Desktop uses it
- Essential for production AI systems

### Learning Path:

**Week 1: MCP Basics**
```
□ What is MCP:
  - Protocol for AI ↔ Tool communication
  - Standardized interface
  - Created by Anthropic
  - Used by Claude, other systems

□ MCP Architecture:
  - MCP Server (provides tools/resources)
  - MCP Client (AI that uses tools)
  - Transport layer (stdio, HTTP, WebSocket)

□ Core concepts:
  - Resources (data sources)
  - Tools (actions the AI can take)
  - Prompts (templates)
  - Sampling (AI-initiated requests)
```

**Week 2-3: Building MCP Servers**
```python
# Example: Simple MCP server
from mcp.server import Server, Tool
from mcp.types import TextContent

# Create MCP server
server = Server("my-tools")

# Define a tool
@server.tool()
async def get_weather(location: str) -> TextContent:
    """Get weather for a location"""
    # Your weather API logic here
    weather_data = await fetch_weather(location)
    return TextContent(
        type="text",
        text=f"Weather in {location}: {weather_data}"
    )

@server.tool()
async def calculate(expression: str) -> TextContent:
    """Evaluate a math expression"""
    result = eval(expression)
    return TextContent(
        type="text",
        text=f"Result: {result}"
    )

# Run server
if __name__ == "__main__":
    server.run()
```

**Week 4-5: MCP Integration**
```
□ Connect MCP servers to AI systems
□ Claude Desktop integration
□ Custom MCP clients
□ Error handling
□ Security considerations
```

**Projects to Try:**
1. Build file system MCP server
2. Database query MCP server
3. Web search MCP server
4. Custom tool server for your workflow
5. Multi-server MCP client

**Advanced Topics:**
- MCP over HTTP
- Authentication and authorization
- Resource subscriptions
- Prompt templates
- Sampling loop

**Resources:**
- MCP Documentation: modelcontextprotocol.io
- GitHub: modelcontextprotocol/servers (examples)
- Claude Code uses MCP extensively!

---

## 💬 TRACK 5: PROMPT ENGINEERING

**What it is:** Crafting prompts to get the best results from AI models

**Why you care:**
- Unlock 10x better results
- Essential for agents and automation
- Most underrated skill in AI

### Learning Path:

**Week 1: Basics**
```
□ Prompt structure:
  - System message (role/context)
  - User message (task)
  - Assistant message (examples)

□ Basic techniques:
  - Be specific and clear
  - Provide examples (few-shot)
  - Set constraints
  - Request step-by-step reasoning
```

**Week 2-3: Advanced Techniques**
```
□ Chain-of-Thought (CoT):
  "Let's think step by step..."

□ Self-Consistency:
  Generate multiple responses, pick best

□ Tree of Thoughts:
  Explore multiple reasoning paths

□ ReAct Pattern:
  Thought → Action → Observation loop

□ Constitutional AI:
  Self-critique and refinement
```

**Week 4: Prompt Patterns**
```python
# Example: Few-shot prompting
prompt = """
You are an expert Python developer.

Examples:
Q: Write a function to reverse a string
A: def reverse_string(s):
    return s[::-1]

Q: Write a function to check if a number is prime
A: def is_prime(n):
    if n < 2:
        return False
    for i in range(2, int(n**0.5) + 1):
        if n % i == 0:
            return False
    return True

Q: Write a function to find the nth Fibonacci number
A: """

# Chain-of-Thought prompting
cot_prompt = """
Solve this problem step-by-step:

Problem: If a train travels 120 miles in 2 hours, and then 90 miles in 1.5 hours, what's its average speed?

Let's think through this:
1. First, calculate total distance
2. Then, calculate total time
3. Finally, compute average speed

Step 1: Total distance = ...
"""

# ReAct prompting
react_prompt = """
You have access to these tools:
- Calculator: for math
- Search: for web search
- Code: for running Python

Task: {task}

Thought: I need to...
Action: [tool_name]
Action Input: [input]
Observation: [result]
Thought: Based on the observation...
... (repeat until solved)
Final Answer: [answer]
"""
```

**Advanced Patterns:**
```
□ Role prompting
□ Persona patterns
□ Template prompting
□ Meta-prompting (prompts that write prompts)
□ Prompt chaining
□ Automatic prompt optimization
```

**Projects to Try:**
1. Build a prompt library
2. Create task-specific templates
3. A/B test different prompts
4. Build a prompt optimizer
5. Multi-turn conversation templates

**Resources:**
- OpenAI Prompt Engineering Guide
- Anthropic Prompt Library
- Paper: "Chain-of-Thought Prompting Elicits Reasoning"
- promptingguide.ai

---

## 🎯 INTEGRATED PROJECT IDEAS

**Combine multiple skills:**

### Project 1: Local AI Assistant
```
Skills: Agents + MCP + Prompts
- Build agent with tool access
- MCP servers for file system, web, code
- Optimized prompts for tasks
- Deploy on your RX 6700 XT
```

### Project 2: Model Optimization Pipeline
```
Skills: Quantization + Distillation
- Take large model (70B)
- Distill to smaller model (7B)
- Quantize to 4-bit
- Deploy locally with minimal quality loss
```

### Project 3: Multi-Model System
```
Skills: All tracks
- Small quantized model (fast responses)
- Large model (complex reasoning)
- Agent decides which to use
- MCP tools for real-world actions
```

---

## 📅 LEARNING SCHEDULE

**Suggested pace (flexible!):**

**Month 1: Foundations**
- Week 1-2: Quantization basics
- Week 3-4: Distillation theory

**Month 2: Agents & MCP**
- Week 1-2: Agent fundamentals
- Week 3-4: MCP basics

**Month 3: Integration**
- Week 1-2: Prompt engineering
- Week 3-4: Integrated projects

**Month 4: Mastery**
- Practice all skills
- Build real projects
- Experiment with R9700 (when you get it!)

---

## 🛠️ YOUR LEARNING ENVIRONMENT

**Current Setup:**
- RX 6700 XT (12GB) - Perfect for learning!
- Custom ROCm 7.11
- PyTorch 2.11
- Open Interpreter

**Coming Soon:**
- + R9700 (32GB) - Run BIGGER experiments!
- Dual-GPU workflows
- Production-scale testing

**Tools to Install:**
```bash
# Quantization
pip install bitsandbytes auto-gptq

# Distillation
pip install transformers datasets

# Agents
pip install langchain openai anthropic

# MCP
pip install mcp

# General
pip install jupyter torch torchvision
```

---

## 📚 LEARNING RESOURCES

**Books:**
- "Hands-On Machine Learning" (Géron)
- "Deep Learning" (Goodfellow)
- "Natural Language Processing with Transformers"

**Papers to Read:**
- GPTQ quantization
- Knowledge Distillation (Hinton)
- ReAct agents
- Chain-of-Thought prompting

**Communities:**
- r/LocalLLaMA (quantization focus)
- r/MachineLearning
- r/ROCm (your specialty!)
- Hugging Face forums

**Practice Platforms:**
- Hugging Face (models & datasets)
- Kaggle (competitions)
- Papers with Code (implementations)

---

## 💡 LEARNING TIPS

**1. Learn by Doing**
Don't just read - experiment!
Every concept → code example → run on your GPU

**2. Start Small**
Quantize small models first
Simple agents before complex ones
Basic prompts before advanced patterns

**3. Document Everything**
Keep notes in markdown
Save successful prompts
Record what works/doesn't work

**4. Iterate**
First version will be imperfect
Improve incrementally
Compare approaches

**5. Use Your GPU!**
This is your advantage
Test everything locally
See real performance

---

## 🎯 MILESTONES

Track your progress:

□ Successfully quantize a model to INT4
□ Distill a model with <5% quality loss
□ Build an agent that uses 3+ tools
□ Create a working MCP server
□ Write prompts that consistently solve tasks
□ Combine all skills in one project

---

## 🚀 WHEN YOU GET THE R9700...

**Your learning will EXPLODE:**

With 32GB VRAM you can:
- Quantize 70B models
- Train larger student models
- Run multiple agents simultaneously
- Host MCP servers with big models
- Experiment at production scale

**This learning investment pays off:**
- Deep expertise = premium rates (when ready)
- Practical skills = real value
- Hands-on experience = credibility

---

**Take your time. Master each concept.**
**The skills are the real asset.** 💎

**I'm here to help with:**
- Explaining concepts
- Debugging code
- Finding resources
- Answering questions
- Celebrating wins! 🎉

Let's build your expertise, one concept at a time! 🚀
