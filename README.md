# VLSI Design Agent

**ECE 425/525 final project.** Harish Kumar Dharavath, Afsah Sharaf Khan and Harper Emerson Gibbs, School of
Electrical, Computing and Software Engineering, University of Arizona. Instructor: Jyotikrishna Dass.

- **Demo video:** [watch on Google Drive](https://drive.google.com/file/d/1_CS_bas3zPC-M3ZVa0vwWyT5Z39ah0E7/view?usp=sharing)
- **Live site:** there is no hosted copy, because new runs need a GPU. One command starts it on your own computer
  (see [Quick start with Docker](#quick-start-with-docker)); then open http://localhost:7860. Without a GPU,
  everything except new model runs works.

![The dashboard on a run of an 8-bit ALU: (A) the learning path, (B) each attempt's own checks next to the hidden test, (C) the attempt's detail tabs, (D) the waveform with mismatches marked](assets/dashboard.png)

*Level 2 on a run of an 8-bit ALU. (A) The learning path. (B) For every attempt, the agent's own checks next to the
hidden reference test. (C) Each attempt's design, testbench, edit & re-test, diff, mismatches, waveform, feedback and
reply. (D) The waveform, with every mismatch marked by a dashed line.*

An LLM (local Ollama, `gemma4:26b`; or MLX on a Mac) writes Verilog from a circuit spec.
Icarus Verilog and Yosys check it, and the tool feedback drives revisions. Final scores come from reference
tests the agent never sees.

The dashboard is also a self-contained course on the subject. It leads from **Level 1 · Beginner** (remember and
understand the ideas) through **Level 2 · Intermediate** (apply and analyze with guided labs on the preconfigured
tool) to **Level 3 · Advanced** (evaluate and create your own design, testbench or prompt strategy), following
Bloom's taxonomy, and has a **Developer view** of the code and data behind every chart. See
[Dashboard](#dashboard).

## Quick start with Docker

Needs Docker with access to an NVIDIA GPU: Docker Desktop with the WSL 2 backend on
Windows, or Docker Engine plus the NVIDIA Container Toolkit on Linux. The containers have
the tool versions the benchmarks used: Icarus Verilog 12, Yosys 0.57+260 (built from
source), Ollama 0.31.2, and the Python packages pinned in `docker/constraints.txt`.

```bash
git clone https://github.com/Harrydhara/VLSI-Design-Agentic-Framework
cd VLSI-Design-Agentic-Framework
docker compose up -d
```

**What you need.** Only new runs with the model need a GPU; gemma4:26b takes about 17 GB.

| Your computer | Command | What works |
|---|---|---|
| NVIDIA GPU, 24 GB | `docker compose up -d` | Everything, at full speed |
| NVIDIA GPU, under 24 GB | `docker compose up -d` | Everything, but model runs are slower: Ollama runs the part of the model that doesn't fit on the GPU on the CPU, which needs about 24 GB of RAM. Not tested by us |
| No NVIDIA GPU | `docker compose up -d --no-deps app` | Everything except new runs with gemma4: the lessons, the four labs, every recorded run and its waveforms, Edit & re-test, your own designs in Level 3, the benchmark charts, Compare, and the scripted demo of the agent loop |

Without a GPU, the Ollama container cannot start, so `--no-deps` starts the dashboard on its own.

Then open http://localhost:7860. The first `up` downloads the app image from GitHub's
container registry (`ghcr.io/harrydhara/vlsi-design-agentic-framework`, published by
`.github/workflows/docker-image.yml` after its tests pass) or, if it cannot, builds it here
(several minutes: Yosys is compiled from source). It also downloads gemma4:26b, about 17 GB
(`docker compose logs -f pull-model` shows the progress). The dashboard starts meanwhile,
and runs work once the download is done. The first model call after each start takes about
1.5 minutes while gemma4 is loaded onto the GPU; later calls run at full speed (~170
tokens/s on an RTX 4090).

- **Your files:** `runs/` and `prompts/custom/` are mounted from the project folder, so
  runs and custom strategies outlive the containers. The model stays in the Docker volume
  `vlsi-agent_ollama-models`. `docker compose down` stops everything and keeps both;
  `docker compose down -v` also deletes the model.
- **Updates:** `docker compose pull`, then `docker compose up -d`. To use your own changes
  instead of the published image: `docker compose up -d --build`.
- **Command line:** any command from this README works in the app container, e.g.
  `docker compose exec app vlsi-agent run adder4` or
  `docker compose run --rm --no-deps app vlsi-agent check-fixtures`.
- **Port:** the dashboard only listens on this computer (it can start runs and write files,
  with no login). If 7860 is taken, set `VLSI_AGENT_PORT=7861` in the shell or a `.env`
  file next to `compose.yaml`.
- **Time zone:** run folders are named by local time. Linux engines pass the host's time
  zone on. Docker Desktop (Windows, macOS) runs containers on UTC unless `.env` has a line
  like `TZ=America/Phoenix`.
- **Ollama already installed:** a 24 GB GPU holds gemma4 only once, so don't let two
  Ollamas load it. To use the one you have (Docker Engine on Linux or in WSL), start only
  the app: `docker compose -f compose.yaml -f compose.host-ollama.yaml up -d app`.
- **One Docker engine per machine:** on Windows, Docker Desktop's WSL integration takes
  over the Docker socket inside a WSL distro that also runs its own engine, and quitting
  Desktop leaves that distro without one until its engine is restarted.
- **Disk:** about 10 GB of images plus 18 GB for the model.

## Setup without Docker (inside WSL Ubuntu)

The tools (Ollama, iverilog, yosys) run in WSL, so the Python environment lives there too.
The virtual environment goes in the Linux home folder because it is much faster than `/mnt/c`.

```bash
cd VLSI-Design-Agentic-Framework   # your clone, e.g. under /mnt/c/Users/<you>/...
python3 -m venv ~/.venvs/vlsi-agent
~/.venvs/vlsi-agent/bin/pip install -e ".[dev]"
```

## Setup on a Mac (Apple silicon, MLX)

Docker on macOS cannot use the Mac's GPU, so everything runs natively. The model runs in
`mlx_lm.server`, which uses Apple's MLX framework. `config/macos-mlx.toml` holds the
settings: the MLX backend, the same Gemma 4 model in MLX format, and the Homebrew tool paths.

```bash
brew install icarus-verilog yosys
cd VLSI-Design-Agentic-Framework
python3 -m venv ~/.venvs/vlsi-agent
~/.venvs/vlsi-agent/bin/pip install -e ".[dev,ui,mlx]"
export VLSI_AGENT_CONFIG=config/macos-mlx.toml   # e.g. in ~/.zshrc; or give --config every time
```

Start the model server in its own terminal and keep it running. The first start downloads
the model (about 15 GB) into `~/.cache/huggingface`.

```bash
~/.venvs/vlsi-agent/bin/mlx_lm.server --model mlx-community/gemma-4-26b-a4b-it-4bit --port 8080
```

Every command in this README then works as written. Some differences from the benchmark setup:

- **Memory:** the 4-bit model's weights alone take about 15 GB of unified memory, so a Mac
  with 24 GB is the practical minimum. On a smaller Mac, set `[llm] model` in a copy of the
  config to a smaller model, e.g. `mlx-community/gemma-4-12B-it-qat-4bit`, and give the
  server the same name.
- **Tool versions:** Homebrew has Icarus Verilog 13 and Yosys 0.70, not 12 and 0.57. All
  fixtures get their expected outcomes, but synthesis cell counts can differ from the report.
- **Ollama:** Ollama also runs natively on a Mac. To use it, keep `config/default.toml`'s
  `[llm]` section and copy only the `[tools]` paths from `config/macos-mlx.toml`.

## Check the environment

```bash
~/.venvs/vlsi-agent/bin/vlsi-agent doctor
```

All checks should say `OK`. Tool paths, the model and its backend (`ollama` or `mlx`) are in
`config/default.toml`. The environment variable `VLSI_AGENT_CONFIG` names a different
default config file, and `VLSI_AGENT_OLLAMA_URL` overrides the model server's address.

To send the model a single prompt (the reply goes to stdout, token usage to stderr):

```bash
~/.venvs/vlsi-agent/bin/vlsi-agent ask "Which Verilog keyword ends a module?"
```

Model settings (`temperature`, `seed`, `think`, `max_output_tokens`, ...) are in the
`[llm]` section of the config. A fixed seed helps, but identical runs on a GPU can
still give different answers, so compare settings over several runs.

## Run the tests

```bash
~/.venvs/vlsi-agent/bin/pytest            # everything
~/.venvs/vlsi-agent/bin/pytest -m "not integration"   # skip tests that need the real tools/model server
~/.venvs/vlsi-agent/bin/pytest -m "not ollama"        # skip only the 3 that need the model server
```

## Dashboard

```bash
~/.venvs/vlsi-agent/bin/pip install -e ".[ui]"   # Gradio and Plotly, once
~/.venvs/vlsi-agent/bin/vlsi-agent ui             # then open http://localhost:7860
```

The page has five tabs, meant to be read from left to right:

| Tab | Bloom's stages | What it holds | Needs |
|---|---|---|---|
| **Start here** | | What the field is, why it matters, who benefits, what to know first, how the levels work | a browser |
| **Level 1 · Beginner** | Remember, Understand | A glossary, six short lessons, four explorers (signed or unsigned, which inputs expose a bug, when a testbench looks, the four verdicts), a quiz | a browser |
| **Level 2 · Intermediate** | Apply, Analyze | Four guided labs that set up the tool for you, then the tool itself: **1. Design and run**, **2. Results**, **3. Benchmarks** | recorded runs: nothing; new runs: the tools (the scripted demo needs no GPU) |
| **Level 3 · Advanced** | Evaluate, Create | **A.** write your own design and testbench and have them judged against the hidden test; **B.** the strategy editor; **C.** compare two runs, with the facts worked out for you and questions to answer, downloadable as `evaluation.md` | the tools; your own strategy also needs the model |
| **Developer view** | | How a click becomes a chart, which function each control calls, every source file, and for any run: its events, where its time went, the messages to and from the model, its files | nothing |

The lessons, quiz and labs are plain Python in `src/vlsi_agent/learn.py`; the labs open the recorded runs in
`runs/`, so they work from a clone without a GPU. A design written in Level 3 is saved as a run in `runs/manual/`
like an edited attempt.

**1. Design and run** (in Level 2): pick a circuit (its specification and module header are shown), a strategy,
one-shot or iterative mode and the model, then press **Generate & test** to watch the run's progress
live. "Scripted demo (no GPU)" replays `examples/scripted_adder4.json` for adder4. Runs
started from the dashboard are saved under `runs/ui/`.

**2. Results** opens any saved run (dashboard, CLI or benchmark): a table of each
attempt's own checks and hidden-test score, then per attempt the design, testbench,
changes from the previous attempt, the hidden test's mismatch lines, the feedback sent to
the model and its reply. The **Waveform** tab re-runs that attempt's design through the
hidden test and plots a time window (Plotly), opening just before the first mismatch,
with dashed lines at the mismatches and the test's expected value under each output.
The **Edit & re-test** tab lets you change an attempt's design or testbench and run exactly
what the agent's attempts get (compile, the testbench, synthesis, the hidden test); the
result is saved as a new run in `runs/manual/`, and the original run is not changed.

**3. Benchmarks** charts any folder under `runs/bench/` (Plotly): hidden-test passes after
1, 2, 3 attempts per strategy (one-shot vs iterative on the same runs), one-shot →
iterative per circuit, how often the agent's own checks rejected correct designs or
accepted wrong ones, revisions that fixed or broke a design, and tokens per run. The
numbers are rebuilt from each run's `history.json`, as the report does.

**Export:** *Export run (.zip)* packs the chosen run folder with a readable `summary.md`
(verdict, each attempt's checks, the hidden test's mismatches, the feedback sent, the
final design). *Export charts and rows* gives the benchmark's charts as one standalone
HTML page (opens offline) and its rows as CSV. The zip holds the raw run files, so
`history.json` keeps the absolute path of the prompts folder; the CSV's paths are
relative to the project.

## Run the agent

```bash
vlsi-agent run adder4                  # iterative: up to [agent] max_attempts (3) attempts
vlsi-agent run adder4 --one-shot       # baseline: one attempt, no revision
vlsi-agent run adder4 --fake examples/scripted_adder4.json   # scripted replies, no GPU needed
vlsi-agent run adder4 --budget 20000 --prompts my_prompts/   # token budget, your own prompts
```

Each attempt asks the model for the design **and its own testbench**. The development
checks (compile, run that testbench, synthesize, look for latches) are the only feedback
the model gets. The loop stops when they pass, when the attempts run out, or before a
model call once the token budget is used up. Then the final design is scored with the
circuit's **hidden reference test**, which the model never sees.

The run status (`dev_passed`, `attempts_exhausted`, `token_budget_exhausted`,
`llm_error`, `duplicate_revision`) describes the development checks. The score is the reference outcome. The two
can disagree: a wrong testbench written by the model can reject a correct design.

**Stopping on a repeated revision (off by default).** With `stop_on_duplicate = true` in the config's `[agent]`
section, the loop also stops when a revision repeats the previous attempt's design (ignoring spacing) and gets the
same check results: sending the same feedback again rarely helps. In the 200 recorded benchmark runs this
happened in 16 of the 86 runs that used more than one attempt. The recorded benchmarks ran without it, so turn it
on only for new comparisons, and report it as a setting (it is saved in each run's `history.json`).

Each run gets a folder under `runs/agent/`: `events.jsonl` (written live),
`history.json` (settings, every attempt, the scores), `attempt_<n>/` (raw reply, design,
testbench, tool logs, the feedback sent), and `reference/attempt_<n>/`.

With `--score-every-attempt`, every attempt's design is scored after the run, not just
the last one. Attempt 1 is exactly what a one-shot run produces, so one run gives both the
one-shot and the iterative score, and shows whether a revision fixed a design or broke
one. Scoring starts only after the loop ends, so it cannot affect the run.

## Benchmark

```bash
vlsi-agent bench                                   # dev circuits, seeds 1-5, default prompts
vlsi-agent bench --prompts prompts/default prompts/examples/tb_timing   # compare strategies
vlsi-agent bench --split heldout --seeds 1-5       # the final comparison only
vlsi-agent bench --out runs/bench/my_run           # give the same folder again to resume
```

Every run is iterative, with every attempt scored by the hidden reference test after the
run. Attempt 1 is exactly a one-shot run, so each run gives a **paired** one-shot and
iterative score, and counts revisions that **fixed** a design or **broke** one. Results
go to `runs/bench/<folder>/`: `rows.csv` (one row per run), `summary.md` and
`summary.json` (tables by strategy, split and circuit: pass counts after each attempt,
compile and synthesis success, tokens, time, and cell counts for passing designs only).

Tune strategies on `dev`. Use `heldout` once, for the final comparison, with seeds you
did not use while tuning.

**Results so far:** `runs/bench/dev-seeds1-5` and `runs/bench/heldout-seeds1-5` hold 200
gemma4:26b runs: one-shot vs. iterative with four strategies (default, tb_timing, spec_first
v1 and v2). The dashboard's **3. Benchmarks** section charts them.

## Changing the strategy

The prompts are plain text in `prompts/default/` (`system.txt`, `task.txt`,
`feedback.txt`) with `{{placeholders}}`. Copy the folder, edit the copy, and run with
`--prompts <folder>` (or set `prompts_dir` in a config copy). A misspelled placeholder
is reported before any model call.

Or use the dashboard's strategy editor (Level 3, section B): load any strategy, edit its templates
(each shows which placeholders it may use), **Check** them, preview them filled in for a
circuit, and **Save** the copy as `prompts/custom/<name>/`, which then appears in the
strategy list. The shipped strategies are never changed, and saving never replaces a
different custom strategy than the one loaded. Every run keeps a copy of the templates it
used in its folder (`prompts/`), so editing a strategy later does not change the record.

A strategy folder can also change the workflow with a `strategy.toml`.
[`prompts/examples/spec_first/`](prompts/examples/spec_first/README.md) uses
`workflow = "spec_first"`: the testbench is written from the specification in its own
conversation before any design exists, the design is written in a second conversation,
and failed checks go to the testbench's author for review before the design is revised.

## Circuits and reference tests

Each circuit has a folder in `circuits/`:

| File | Who sees it | Purpose |
|---|---|---|
| `spec.toml` | the agent | Description and exact ports; `split` is `dev` (tune prompts on these) or `heldout` (final comparison only) |
| `reference_tb.v` | never the agent | Hidden reference test used for final scoring |
| `fixtures/*.v` + `fixtures/expected.toml` | developers | Known-correct and deliberately faulty designs, each with its expected outcome |

```bash
vlsi-agent circuits                                  # list circuits
vlsi-agent evaluate adder4 my_adder.v --waveform     # score any Verilog file; files go to runs/evaluate/
vlsi-agent check-fixtures                            # every fixture must get its expected outcome
```

Outcomes: `pass`, `fail`, `compile_error` (including a wrong port name), `timeout`, or
`error` (the simulator crashed, or no result line appeared).

## Testbench convention

A testbench reports its score by printing exactly this line before `$finish`:

```verilog
$display("RESULT: %0d/%0d passed", passed, total);
```

The simulator's exit code is not enough: `vvp` exits 0 even when a testbench never
checks anything or forgets `$finish`. A run counts as passing only if `vvp` exits 0
before the timeout **and** the last `RESULT` line shows `passed == total` with `total > 0`.

Reference tests print `RESULT __RESULT_TOKEN__: ...` instead. The placeholder is
replaced with a random token on every run and only that line counts, so a generated
design that prints its own `RESULT` line and calls `$finish` cannot fake a pass.

Reference tests also print failures as `MISMATCH at <t> ns...` (the first 5), and dump
waveforms only on request: `+vcd` writes `reference.vcd`, and `+vcd_from=<ns>` /
`+vcd_until=<ns>` limit it to a window. Copy the block from an existing `reference_tb.v`
when adding a circuit; the dashboard relies on both.

## Layout

| Path | What it holds |
|---|---|
| `config/default.toml` | Model, pinned EDA tool paths, tool timeouts |
| `config/macos-mlx.toml` | The same for a Mac: the MLX model server and Homebrew tool paths |
| `Dockerfile` | The app image: Icarus Verilog, Yosys built from the benchmark commit, the package and dashboard |
| `compose.yaml` | The Docker stack: app, Ollama on the GPU, one-time model download |
| `compose.host-ollama.yaml` | Override: the app uses an Ollama already running on the machine |
| `docker/constraints.txt` | Exact Python package versions for the image |
| `.github/workflows/docker-image.yml` | Builds, tests and publishes the image to ghcr.io on every push to `main` |
| `src/vlsi_agent/` | The Python package (`cli.py`, `config.py`, `doctor.py`, ...) |
| `src/vlsi_agent/eda.py` | Runs iverilog, vvp and Yosys with timeouts; returns structured results |
| `src/vlsi_agent/circuits.py` | Loads and validates circuit folders |
| `src/vlsi_agent/evaluate.py` | Scores a design with a circuit's hidden reference test |
| `src/vlsi_agent/llm.py` | Ollama and MLX clients, scripted `FakeLLM` for tests, Verilog extraction from replies |
| `src/vlsi_agent/agent.py` | The generate / check / revise loop, event log, history export |
| `src/vlsi_agent/bench.py` | Benchmark runner (resumable) and summary tables |
| `src/vlsi_agent/devcheck.py` | Development checks: the only feedback the model sees |
| `src/vlsi_agent/prompts.py` | Loads and fills the prompt templates |
| `src/vlsi_agent/dashboard.py` | The Gradio dashboard (`vlsi-agent ui`): the five tabs and their callbacks |
| `src/vlsi_agent/learn.py` | The learning path: lessons, explorers, the quiz and the guided labs |
| `src/vlsi_agent/compare.py` | Level 3: what happened in a run, and the comparison of two runs |
| `src/vlsi_agent/devview.py` | Developer view: source browser, a run's events, timing, files and messages |
| `src/vlsi_agent/runview.py` | Reads saved run folders for the dashboard's results view |
| `src/vlsi_agent/benchview.py` | Reads benchmark folders and draws the dashboard's benchmark charts |
| `src/vlsi_agent/strategy_editor.py` | Loads, checks, previews and saves strategies for the dashboard's editor |
| `src/vlsi_agent/waveform.py` | Windowed reference-test VCD dumps, VCD parser, Plotly waveform figure |
| `prompts/default/` | The starter agent's prompts |
| `examples/` | Scripted replies for running without a GPU |
| `assets/` | The screenshot at the top of this README |
| `circuits/` | Circuit specs, reference tests and fixtures |
| `tests/` | pytest tests |

## Team contributions

- **Harish Kumar Dharavath** led implementation: the agent loop and model integration, the dashboard's callbacks and
  saved-run compatibility, and the reproducible Docker deployment.
- **Afsah Sharaf Khan** led verification: the hidden reference tests and their fixture expectations, and the
  regression checks that every correct and faulty design behaves as intended.
- **Harper Emerson Gibbs** led evaluation: the frozen comparison settings for the benchmark, and the benchmark and
  latency summaries behind the results.

## Acknowledgments

The project builds on these third-party models and open-source tools:

- **[Gemma 4](https://ai.google.dev/gemma)** (Google DeepMind), the model, as `gemma4:26b` through Ollama and
  `gemma-4-26b-a4b-it-4bit` through MLX
- **[Ollama](https://ollama.com)** and **[MLX LM](https://github.com/ml-explore/mlx-lm)**, which serve the model
- **[Icarus Verilog](https://steveicarus.github.io/iverilog/)**, which compiles and simulates the Verilog
- **[Yosys](https://yosyshq.net/yosys/)**, which synthesizes it
- **[Gradio](https://www.gradio.app)** and **[Plotly](https://plotly.com/python/)**, the dashboard and its charts
- **[pytest](https://pytest.org)** for the tests, and **[Docker](https://www.docker.com)** for the containers

We thank our instructor, Jyotikrishna Dass, for feedback on the mid-project report that shaped the learning path.
