# C/C++ Static Analysis Warning Validation

### Usage

Create an `llm_api.json` file in the project directory:
```json
{
    "api_key": "Your LLM api key",
    "base_url": "Your LLM base url",
    "model": "Your model name"
}
```

### Environment Setup

Requirements:

- Ubuntu >= 22.04
- CodeQuery >= 0.24.0
- Python >= 3.10
- langchain == 1.2.13
- langchain-openai == 1.1.12

Install CodeQuery:

```bash
sudo apt-get update
sudo apt-get install codequery
```

Ensure that the installed CodeQuery version is at least 0.24.0.

Install the Python dependencies using the exact versions below:

```bash
python3 -m pip install langchain==1.2.13 langchain-openai==1.1.12
```

**Version compatibility: Both older and newer LangChain versions may cause problems. Follow the exact `langchain` and `langchain-openai` versions above for the recommended configuration.**

### Configuration

Edit [`src/config.py`](src/config.py) to configure the default language model, logging, and condition validation limits. It reads `llm_api.json` from the current working directory, so place that file in `StaticWarningValidate` and run commands from that directory.

The `api_key`, `base_url`, and `model` fields in `llm_api.json` set `API_KEY`, `BASE_URL`, and `MODEL`, respectively. These values initialize the shared `default_model` (`ChatOpenAI`). Its request timeout is `600` seconds and its `reasoning_effort` is `"medium"`; both can be changed in `src/config.py`.

| Setting | Default | Description |
| --- | --- | --- |
| `PRINT_LOG` | `True` | Enable client log output. |
| `CONDITION_VOTE_TIMES` | `1` | Number of judge attempts per condition |
| `CONDITION_JUDGE_MAX_TURN` | `2` | Maximum voting rounds per condition when no result wins the vote. |
| `CONDITION_CHECK_MAX_TURN` | `3` | Maximum analysis and checking attempts for each individual condition judgment. |
| `CONDITION_GENERATE_MAX_TURN` | `5` | Maximum generation and checking attempts within one condition-generation run. |
| `CONDITION_GENERATE_RETRY_TIMES` | `3` | Maximum condition-generation runs, including the initial run, when generation fails or returns an invalid format. |

Keep the counts and limits as positive integers. Increasing them can increase model usage and validation time.

### Command-Line Interface

Run the commands from the `StaticWarningValidate` directory.

Validate a single warning:

```bash
python3 src/main.py validate \
  --project-dir /path/to/project \
  --static-analysis-result static-analysis-result_str \
  --res-path /path/to/results \
  --database-path /path/to/database \
  --try-times 5 \
  --max-parallel 5
```

Validate a batch of warnings in a project(with CodeQuery database built only once):

```bash
python3 src/main.py validate_project \
  --project-dir /path/to/project \
  --project-name example \
  --warning-name-list warning_1_str warning_2_str \
  --static-analysis-result-list static-analysis-result_1_str static-analysis-result_2_str \
  --res-path /path/to/results \
  --database-path /path/to/database \
  --try-times 5 \
  --max-parallel 5 \
  --max-parallel-warnings 1
```

The two lists must have the same length, with entries matched by position. Enclose warning texts containing spaces in quotes. `--try-times` and `--max-parallel` defaults to `5`; and `--max-parallel-warnings` default to `1`. These options must be positive integers. All other options are required. Results are written to the output directory.

Run `python3 src/main.py --help`, `python3 src/main.py validate --help`, or `python3 src/main.py validate_project --help` to view help.
