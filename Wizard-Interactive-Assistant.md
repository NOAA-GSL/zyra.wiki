The Wizard is an interactive assistant that suggests and runs `datavizhub` CLI commands.

- Autocomplete: When `prompt_toolkit` is installed (via extra `wizard`), the REPL offers
  completions for command names, common options, and file paths for `--input/--output`.
- Edit-before-run: After suggestions, choose to run, edit, or cancel. Edited commands
  are re‑sanitized to keep only `datavizhub ...` lines and strip inline `#` comments.

Flags and env vars
- `--edit`: always open the editor before running.
- `--no-edit`: skip edit prompt and run/cancel only.
- `DATAVIZHUB_WIZARD_EDITOR_MODE`: `always`, `never`, or `prompt` (default).

Editor behavior
- If `prompt_toolkit` is available: inline multi‑line edit buffer.
- Else: `$VISUAL`/`$EDITOR` is used if set; otherwise a simple stdin multi‑line prompt.

Install
- `poetry install -E wizard` or `pip install 'datavizhub[wizard]'`.

LLM configuration
- Provider selection: `--provider openai|ollama|mock` or env `DATAVIZHUB_LLM_PROVIDER`.
- Model selection: `--model <name>` or env `DATAVIZHUB_LLM_MODEL`.
- Ollama base URL: env `OLLAMA_BASE_URL` (or `OLLAMA_HOST`) like `http://localhost:11434`.
- OpenAI: env `OPENAI_API_KEY` and optional `OPENAI_BASE_URL`.
- .env support: the wizard will load a local `.env` if present (non‑overriding) so these env vars are picked up in dev containers.

Interactive argument resolution
- REPL mode: after suggesting commands, the wizard asks for any missing required arguments based on the capabilities manifest, then runs.
- One‑shot mode (`--prompt`): by default, it fails fast if required arguments are missing. Use `--interactive` to allow follow‑up questions and supply the missing values before execution.
- Logging: when `--log` is enabled, questions and answers are appended as JSONL events with `type: arg_resolve`.

YAML config (`~/.datavizhub_wizard.yaml`)
- Legacy keys at root are still supported: `provider`, `model`.
- Nested `llm` section is preferred and supports `base_url`:
  
  ```yaml
  llm:
    provider: ollama
    model: gemma3:12b
    base_url: http://host.docker.internal:11434
  ```

Connectivity test
- Check your setup quickly:
  - `datavizhub wizard --test-llm`
  - Example output:
    - `✅ Connected to Ollama (gemma3:12b) at http://host.docker.internal:11434`
    - `❌ Failed to reach Ollama at http://localhost:11434: ...`

Running with Ollama in Docker
- macOS/Windows: `host.docker.internal` usually resolves to the host.
- Linux: add `--add-host=host.docker.internal:host-gateway` or use the docker gateway IP (e.g., `http://172.17.0.1:11434`).
- External binding: start Ollama with `OLLAMA_HOST=0.0.0.0 ollama serve` so the container can connect.
