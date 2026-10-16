# Installation

```bash
pip install distribatch
```

The core package is small (pydantic, pandas, pyarrow, cloudpickle). Everything heavy
is an **extra**: install only what your engines and backends need. `import distribatch`
never imports torch, vLLM, pyspark, openai or mlflow. When something is missing, you
get a `MissingDependencyError` that names the extra to install.

| extra | contents | needed for |
|---|---|---|
| `openai` | openai | OpenAI-compatible APIs, Databricks Model Serving |
| `transformers` | torch, transformers, accelerate | the `transformers` engine; converting Whisper for `faster_whisper` |
| `audio` | soundfile, scipy | decoding audio for local speech models |
| `whisper` | faster-whisper | the `faster_whisper` engine |
| `vllm` | vllm | the `vllm` engine (Linux + CUDA GPU) |
| `mlflow` | mlflow-skinny | Unity Catalog models; `RunStats.log_to_mlflow` |
| `databricks` | databricks-sdk | Databricks auth when `DATABRICKS_HOST`/`TOKEN` aren't set |
| `spark` | pyspark | the `spark` backend outside Databricks |
| `all` | everything above | |

Typical combinations:

```bash
pip install "distribatch[openai]"                         # APIs only
pip install "distribatch[vllm,mlflow]"                    # LLMs/embedders from UC on GPUs
pip install "distribatch[whisper,transformers,audio,mlflow]"  # Whisper from UC
pip install "distribatch[transformers,audio]"             # CPU / laptop
```

Python 3.10 or newer. Databricks Runtime 13.3 LTS and newer (pyspark is preinstalled,
so the `spark` extra is not needed there).

## On Databricks

Notebook-scoped install. It is distributed to the executors too:

```python
%pip install "distribatch[openai,vllm,mlflow]"
dbutils.library.restartPython()
```

For jobs, add the package as a cluster or job library (PyPI). See the
[Databricks Guide](Databricks-Guide) for cluster types, credentials and GPU setup.

## Audio formats

Local speech engines decode audio with libsndfile (wav, flac, ogg, mp3, aiff). Other
formats (m4a/aac, webm, …) are decoded with an `ffmpeg` binary when one is on the
`PATH`. The OpenAI-compatible engine uploads files as they are.
