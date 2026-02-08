# Multi-Agent Research Team

A collaborative AI research system built using multiple specialized agents that coordinate through compressed context sharing.  
The system enables parallel research, fact verification, debate, and synthesis while significantly reducing token usage and API costs.

---

## 📌 Project Overview

The **Multi-Agent Research Team** simulates a real-world research group using AI agents with distinct roles:

- **Researcher Agent** – Gathers and explores information
- **Critic Agent** – Verifies facts, challenges assumptions, and finds flaws
- **Synthesizer Agent** – Combines validated insights into structured knowledge
- **Writer Agent** – Produces clear, well-cited research reports

To optimize performance and cost, the system uses **compressed context sharing (ScaleDown)**, allowing agents to collaborate efficiently without exceeding context limits.

---

## 🎯 Key Objectives

- Enable **parallel research** using multiple AI agents
- Reduce **token usage and API cost** through context compression
- Simulate **debate and consensus** among agents
- Generate **high-quality research reports** with source attribution
- Compare **multi-agent vs single-agent** research performance

---

## 🏗️ System Architecture
User Query
│
▼
Message Queue
│
├── Researcher Agent ──┐
├── Critic Agent ──┤ (Parallel Execution)
├── Synthesizer Agent ──┤
└── Writer Agent ──┘
│
▼
Compressed Shared Context (ScaleDown)
│
▼
Final Research Report


---

## ⚙️ Technical Specifications

- **Framework:** LangGraph
- **Architecture:** Multi-Agent System
- **Agents:** Researcher, Critic, Synthesizer, Writer
- **Context Optimization:** ScaleDown (compressed context sharing)
- **Coordination:** Message Queue
- **Decision Logic:** Consensus Mechanism
- **Output:** Structured research reports + performance metrics

---

## ✨ Key Features

- 🔍 Parallel research across multiple agents  
- 🧪 Fact verification and critique simulation  
- 🧠 Debate-based consensus building  
- 📝 Automated research report generation  
- 📚 Source attribution and traceability  
- 📉 Token usage and cost optimization  
- 📊 Agent performance comparison dashboard  

---

## 🚀 ScaleDown Benefits

- Reduces inter-agent token transfer by **~70%**
- Enables **10+ agent conversations** (vs 3–4 normally)
- Supports **5× larger research scope**
- Maintains long-term context efficiently

---

## 📦 Deliverables

- Multi-agent research system
- Automated research report generator
- Agent performance dashboard
- Comparison study:
  - Single-agent vs Multi-agent approach
  - Token usage
  - Accuracy
  - Execution time

---

## 🧪 Example Use Cases

- Literature review automation
- Technical topic research
- Market & competitive analysis
- Policy or legal research synthesis
- Academic research assistance

---

## 📈 Evaluation Metrics

- Token consumption
- Research accuracy
- Fact consistency
- Time to completion
- Quality of final report

---

## 🛠️ Installation & Setup

```bash
git clone https://github.com/your-username/multi-agent-research-team.git
cd multi-agent-research-team
pip install -r requirements.txt
