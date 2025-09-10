# WARP.md

This file provides guidance to WARP (warp.dev) when working with code in this repository.

Project overview
- Purpose: A suite of Python benchmarks that replay realistic and synthetic multi-round QA workloads against an OpenAI-compatible inference server (e.g., vLLM). The suite measures TTFT (time to first token), generation throughput, and related metrics under controlled QPS/concurrency.
- Scenarios:
  - ShareGPT replay (real conversations)
  - Synthetic multi-round QA (short/long input variants)
  - Real multi-round QA (CxS sweep of concurrency × session depth)
  - Agentic QA (multi-agent, trace-driven interactions)

Common commands
1) Local setup
- Python ≥3.8. Recommended per-repo venv:
  ```bash
  python3 -m venv .venv && source .venv/bin/activate
  pip install -r requirements.txt
  # For real multi-round QA plotting, add:
  pip install -r real-multi-round-qa/requirements.txt
  ```

2) Run a single scenario
- ShareGPT (default QPS = 1.34)
  ```bash
  ./sharegpt/run.sh <model> <base_url> <save_file_key>
  # multiple QPS
  ./sharegpt/run.sh <model> <base_url> <save_file_key> 1.34 2.0 3.0
  ```
- Synthetic: short input/short output (default QPS = 15)
  ```bash
  ./synthetic-multi-round-qa/short_input_short_output.sh <model> <base_url> <save_file_key>
  # multiple QPS
  ./synthetic-multi-round-qa/short_input_short_output.sh <model> <base_url> <save_file_key> 15 20 25
  ```
- Synthetic: long input/short output (default QPS = 0.1)
  ```bash
  ./synthetic-multi-round-qa/long_input_short_output_run.sh <model> <base_url> <save_file_key>
  # multiple QPS
  ./synthetic-multi-round-qa/long_input_short_output_run.sh <model> <base_url> <save_file_key> 0.1 0.2 0.3
  ```
- Agentic QA (trace-driven, writes summary.csv)
  ```bash
  python3 agentic/agentic-qa.py \
    --num-agents 3 \
    --model meta-llama/Llama-3.1-8B-Instruct \
    --user-request-interval 3 \
    --new-user-interval 5 \
    --base-url http://localhost:8000 \
    --trace-file agentic/demo.jsonl
  ```

3) Run multiple scenarios together
- Orchestrator (runs any combination in one go):
  ```bash
  ./run_benchmarks.sh <model> <base_url> <save_file_key> all
  ./run_benchmarks.sh <model> <base_url> <save_file_key> sharegpt short-input
  ./run_benchmarks.sh <model> <base_url> <save_file_key> sharegpt short-input 1.34 2.0 3.0
  ```

4) Result processing
- TTFT summary (CSV in → printed metrics out):
  ```bash
  python3 synthetic-multi-round-qa/multi-round-qa.py --process-summary <your_csv>
  ```
- ITL (Inter-Token Latency):
  ```bash
  python3 synthetic-multi-round-qa/calculat_itl.py
  ```
- Real multi-round QA plotting (CxS heatmap and selection):
  ```bash
  # After generating JSON results via real-multi-round-qa/multi-round-qa.py
  python3 real-multi-round-qa/plot.py <results_dir> <out_png>
  ```

5) ShareGPT dataset preparation
```bash
bash sharegpt/prepare_sharegpt_data.sh -l 200 -m 5 -s 3
# then run the benchmark scripts above
```

6) Docker and Kubernetes
- Build and run Docker locally (see README for environment variables and volume mounts):
  ```bash
  docker build -t your-registry/benchmark:latest .
  docker run -e MODEL="meta-llama/Llama-3.1-8B-Instruct" \
             -e BASE_URL="http://vllm-service:8000" \
             -e SAVE_FILE_KEY="benchmark_results" \
             -e SCENARIOS="all" \
             -e QPS_VALUES="1.34 2.0 3.0" \
             -v /path/to/results:/app/results \
             your-registry/benchmark:latest
  # Or use the pre-built image: lmcache/lmcache-benchmark
  ```
- Kubernetes job (replace image/PVC in YAML):
  ```bash
  kubectl apply -f benchmark-job.yaml
  kubectl get jobs
  kubectl logs job/benchmark-job
  ```

Notes on endpoints and environment
- All benchmarks target an OpenAI-compatible HTTP server. Scripts ensure base_url ends with /v1 automatically.
- Toggle API surface for ShareGPT/Synthetic (completions vs chat.completions):
  ```bash
  export USE_CHAT_COMPLETIONS=true  # default is false
  ```
- Some scenarios add an x-user-id header per session (useful for KV cache systems like LMCache).
- Output naming: CSVs include scenario and QPS (e.g., <save_file_key>_short_input_output_<qps>.csv).

High-level architecture
- Shared request core
  - Each scenario uses an async RequestExecutor backed by openai.AsyncOpenAI with streaming. The base URL is normalized to include /v1. For each request we record:
    - TTFT (time to first token)
    - Generation time
    - Token counts (prompt/completion) when provided by the server
    - Timestamps (launch_time, finish_time)
- Workload orchestration
  - Synthetic multi-round QA: UserSession and UserSessionManager create many concurrent sessions, schedule per-user request gaps to achieve target QPS, support warm-up, and accumulate per-session metrics into a CSV.
  - ShareGPT: Replays filtered conversation turns at fixed QPS with a warm-up phase, then writes sorted CSVs for deterministic analysis.
  - Real multi-round QA (CxS): Sweeps concurrency (C) and session depth (S) independently to isolate compute vs KV cache pressure, writes JSON per run, and provides plotting/selection of the best (C, S).
  - Agentic QA: Multi-agent interactions are driven by per-round traces (JSONL). If a single model or base URL is provided, it’s replicated across agents; otherwise, provide one per agent.
- Orchestration layer
  - run_benchmarks.sh dispatches a sequence of scenario-specific scripts (ShareGPT, synthetic short/long, long-long variant), forwarding model/base URL/QPS and composing output filenames. Warm-up is handled inside each scenario script.

CI and packaging
- CI: .github/workflows/docker-build-push.yml builds and tags Docker images on pushes/PRs to main and dev, and pushes to Docker Hub and GHCR (registry credentials provided via repository secrets).
- Packaging: pyproject.toml (hatchling) declares minimal runtime deps and includes sharegpt and synthetic-multi-round-qa as packages. Dockerfile sets PYTHONPATH=/app and installs with uv into a venv.

Linting and tests
- This repository does not define a lint config or a Python test suite. There are no built-in commands to run lint or unit tests.

Pointers to in-repo docs
- Root README.md: scenarios, unified runner, Docker/Kubernetes usage, and output naming
- sharegpt/README.md: dataset prep and run details
- synthetic-multi-round-qa/README.md: scenario configs and scripts
- real-multi-round-qa/README.md: CxS methodology, running and plotting
- agentic/README.md: agentic QA command-line usage

