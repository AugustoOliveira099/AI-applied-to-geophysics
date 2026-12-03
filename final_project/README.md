# Final Project

- **Course:** PPGEEC2327 – Tópicos Especiais em Processamento Inteligente da Informação: Inteligência Artificial Aplicada à Geofísica *(Special Topics in Intelligent Information Processing: Artificial Intelligence Applied to Geophysics)*
- **Program:** Graduate Program in Electrical and Computer Engineering (PPgEEC), Universidade Federal do Rio Grande do Norte (UFRN)
- **Instructor:** Prof. Dr. Tiago Barros
- **Author:** José Augusto Agripino de Oliveira

**Code:** [model2ai/seismic-cognitive-assistant](https://github.com/model2ai/seismic-cognitive-assistant)

---

## Assignment

The final project asks for:

> *Development of a Machine Learning model applied to geological or geophysical data (real seismic, well logs, or geochemical data).*

For this assignment I am presenting **LISA (Language-based Intelligent Seismic Assistant)**, which I have been developing as part of my master's research. LISA is an LLM-based multi-agent system for exploring and quality-checking (QC) real seismic data in SEG-Y format using natural language.

## Motivation

Before seismic data is processed or interpreted, a specialist checks the file structure, acquisition geometry, sampling and signal. In practice, even this first screening requires domain-specific software or custom scripts. SEG-Y files mix waveform samples with heterogeneous binary and trace headers, and surveys are large. Also, a plausible-looking figure can still be wrong: the wrong subset of traces, the wrong order of operations, or the wrong parameter.

## What LISA does

LISA separates **interpretation** from **computation**:

- **The LLM interprets the user's intent.** It decides which operation to call, with which arguments and in what order.
- **Deterministic Python tools do the computation.** The LLM never computes seismic results itself. All calculations run in auditable code.

LISA has **17 deterministic tools**, shared by every architecture:

| Group | Tools | Examples |
|---|---|---|
| Data preparation | 5 | filter traces, sort by header keys, percentile clipping |
| Visualization and signal analysis | 6 | seismic sections, wiggle plots, F-K spectrum, STFT, envelope, RMS amplitude |
| Header plots | 4 | fold, header scatter plots |
| Header information | 2 | header and file summaries |

Trace headers are converted once to Parquet. After that, metadata access takes less than 1 ms.

Example request: *"Analyze how the energy is distributed across frequency and wavenumber, using only the traces with CDP 1000, sorted by CDP and offset, with amplitudes clipped at the 95th percentile."* The agent has to infer the valid sequence: filter → clip → sort → F-K. The prompt never names a tool or the F-K transform.

## Coordination architectures

The project compares three agent-coordination topologies on top of the same tools. Only the coordination strategy changes. Tools, prompts, model, references and evaluation criteria stay the same.

| Architecture | Agents | How it works |
|---|---|---|
| **ReAct** | 1 | A single LLM with all 17 tools, in a reason → act → observe loop |
| **Orchestrator-Workers** | 3 | The orchestrator answers header questions and delegates to a data-preparation worker (5 tools) and a visualization/signal worker (10 tools) |
| **Plan-and-Execute** | 3 roles | A planner writes an ordered plan, an executor runs one step per turn, and a replanner finishes or revises the plan (at most 10 turns) |

## Evaluation

The benchmark has **6,750 end-to-end runs**:

**15 tasks × 3 phrasings × 5 repetitions × 3 architectures × 5 LLMs × 2 SEG-Y files**

- **Tasks** cover all tools and fall into three classes:
  - direct header and visualization tasks (5)
  - transforms and attributes, both single-step and 4-step pipelines (8)
  - plausible requests that no tool supports (2), where the correct answer is to refuse
- **LLMs:** deepseek-v4-flash, deepseek-v4-pro, gpt-5.4-nano, gpt-5.4 and o3, all at temperature 0.
- **Data:** two real pre-stack SEG-Y files provided by ANP (~49 MB with negative offsets, ~1.6 GB with positive offsets).
- **Correctness is measured on the numbers, not on the image.**
  - Numerical tasks compare the data behind each figure with deterministic reference outputs (`allclose`).
  - The text task uses an LLM judge checked against facts extracted from the SEG-Y file by script.
  - Refusal tasks use a refusal judge with a deterministic safeguard: producing any figure is a fail.
  - Uncertainty comes from a per-task bootstrap, paired across architectures.

## Key results

Accuracy (%) over 225 runs per cell. OW = Orchestrator-Workers, P&E = Plan-and-Execute. An asterisk marks a result below another architecture with p < 0.05 on both files.

| Model | D1: OW | D1: ReAct | D1: P&E | D2: OW | D2: ReAct | D2: P&E |
|---|---:|---:|---:|---:|---:|---:|
| deepseek-v4-flash | 93.8 | 92.0 | 89.3 | 94.2 | 90.2 | 89.8 |
| deepseek-v4-pro | 92.0 | 90.2 | 91.1 | 91.6 | 88.0 | 95.1 |
| gpt-5.4-nano | 68.0* | 88.0 | 85.3 | 64.4* | 90.7 | 83.1 |
| gpt-5.4 | 80.9* | 92.9 | 93.3 | 81.3* | 93.8 | 96.0 |
| o3 | 86.2 | 91.1 | 79.6* | 83.6 | 93.3 | 82.7* |

- **No architecture is best for every model.** With the right architecture for each model, accuracy ranges from 88.0% to 96.0% on both files.
- **ReAct has the lowest mean latency** (15.92 s, compared with 32.63 s for Orchestrator-Workers and 35.54 s for Plan-and-Execute). LLM calls account for 86% to 97% of response time. The seismic computation itself takes 1 to 2.4 s per run.
- **Explicit planning helps the system refuse unsupported requests.** On the near-offset section task, Orchestrator-Workers refused correctly 59% of the time, Plan-and-Execute 51% and ReAct only 15%.
- **Cost:** the full benchmark cost US$ 228.21.

The coordination strategy is therefore a deployment parameter. It should be chosen together with the model, the acceptable latency and the cost.

## Repository

All source code is available at [model2ai/seismic-cognitive-assistant](https://github.com/model2ai/seismic-cognitive-assistant). This includes the tools, the three architectures and the benchmark. See the repository for installation and usage instructions.

## Acknowledgments

Petrobras, through the project *"Assistente cognitivo para dados geofísicos"*; ANP, through the R&D clause; and CAPES.
