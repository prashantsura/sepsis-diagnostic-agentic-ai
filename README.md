# Agentic AI for Sepsis Diagnostic Reasoning 🏥🤖🧠

An advanced research project and implementation framework demonstrating the application of **Agentic Multi-Agent Orchestration** to automate complex clinical diagnostic reasoning for high-risk Sepsis cases. Built as part of the *AI in Healthcare* curriculum, this system leverages conversational agent networks (using Microsoft AutoGen and LangChain comparison) to simulate a collaborative clinical panel of virtual medical specialists.

---

## 🌟 Key Capabilities & Features

*   **Virtual Medical Expert Panel (RPA-Orchestrator)**: Implements a multi-agent conversational consensus workflow mapping virtual doctor roles:
    *   **Primary Care Physician (PCP)**: Initial patient intakes and symptom review.
    *   **Intensive Care Specialist / Critical Care**: Emergency intervention recommendations.
    *   **Lab Pathologist**: Diagnostic lab interpretations and organ dysfunction tracking.
    *   **Chief Medical Officer / Consensus Node**: Evaluates specialist arguments, aggregates findings, and compiles the final clinical diagnostic assessment.
*   **System-Based Diagnostic Workflows**: AutoGen group chat routines simulating actual clinical diagnostics protocols (e.g., SOFA - Sequential Organ Failure Assessment scoring).
*   **LangChain vs. AutoGen Architectural Auditing**: Houses detailed workflow comparisons evaluating LangChain's linear chain-of-thought routing against AutoGen's non-linear, multi-agent conversational state machines in clinical contexts.
*   **Structured Research Publication**: Contains ACM-formatted publications and drafts (`Sepsis_Diagnostic_Reasoning_ACM.tex` / `.docx`) outlining the methodology, agent interaction patterns, safety boundaries, and quantitative evaluation of AI consensus accuracy.
*   **Exemplary Slide Deck & Presentation Assets**: Formatted professional presentations (`High Risk Project.pptx`) and workflows detailing clinical architecture to stakeholders.

---

## 📂 Repository Structure

*   [`AgenticAI.ipynb`](file:///C:/Users/Prashant/Documents/AI/Code/HighRiskProject/AgenticAI.ipynb): Core Jupyter Notebook containing the executable AutoGen group-chat setup, system prompts for all clinical agents, and multi-agent execution traces.
*   [`Sepsis_Diagnostic_Reasoning_ACM.tex`](file:///C:/Users/Prashant/Documents/AI/Code/HighRiskProject/Sepsis_Diagnostic_Reasoning_ACM.tex): LaTeX source for the academic paper describing the agentic reasoning framework.
*   [`AutogenWorkflow.png`](file:///C:/Users/Prashant/Documents/AI/Code/HighRiskProject/AutogenWorkflow.png) / [`LangchainWorkflow.png`](file:///C:/Users/Prashant/Documents/AI/Code/HighRiskProject/LangchainWorkflow.png): Diagrams mapping the conversational routing and state-machine design.
*   [`submission/`](file:///C:/Users/Prashant/Documents/AI/Code/HighRiskProject/submission): Holds the final submitted project deliverables (compiled research reports, presentation slides, and notes).
*   [`.gitignore`](file:///C:/Users/Prashant/Documents/AI/Code/HighRiskProject/.gitignore): Ensures transient data, local notebook caches (`.ipynb_checkpoints`), and large video attachments (`.mp4`) are excluded from Git indexing.

---

## ⚙️ Configuration & Setup

### 1. Installation
Install core dependencies:
```bash
pip install pyautogen langchain openai pandas
```

### 2. Configure API Keys
To execute the multi-agent simulation notebook, configure your OpenAI key (or other model providers):
```bash
export OPENAI_API_KEY="your-api-key-here"
```

### 3. Running the Simulation
Open the Jupyter notebook inside your environment and run all cells to trace the agentic medical consultation:
```bash
jupyter notebook AgenticAI.ipynb
```
