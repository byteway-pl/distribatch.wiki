# Quickstart

## 1. A dry run without any model

`fake` is a built-in model that echoes its input. Use it to check templates and
outputs before spending anything:

```python
import distribatch as dib

rows = [{"id": 1, "review": "Great product!"}, {"id": 2, "review": "Broke after a day."}]
job = dib.GenerateJob(model="fake", prompt="Classify the sentiment: {review}")
for row in job.run(rows):
    print(row["output"], row["output_error"], row["output_meta"]["model_id"])
```

`run()` returns the input rows plus `output`, `output_error` and `output_meta`
([Output Contract](Output-Contract)).

## 2. Structured output from an API model

```python
from pydantic import BaseModel

class Sentiment(BaseModel):
    label: str          # positive | negative | neutral
    confidence: float

job = dib.GenerateJob(
    model=dib.models.openai("gpt-4o-mini", api_key_env="OPENAI_API_KEY"),
    prompt="Classify the sentiment of this review:\n{review}",
    output_schema=Sentiment,
)
print(job.run(rows)[0]["output"])   # {'label': 'positive', 'confidence': 0.97}
```

## 3. The same job on a Spark DataFrame

```python
out = job.run(spark_df, backend="spark", partitions=8)
out.write.saveAsTable("main.ml.reviews_scored")      # inference runs here
print(dib.summarize(spark.table("main.ml.reviews_scored")))
```

`output` becomes a Spark struct matching `Sentiment`.

## 4. Embeddings and transcription

```python
vectors = dib.EmbedJob(
    model=dib.models.path("/Volumes/main/ml/weights/bge-small-en-v1.5"),
    text="{title}\n\n{body}",
    normalize=True,
).run(spark_df, backend="spark", output_col="embedding")

audio = spark.read.format("binaryFile").load("/Volumes/main/raw/calls/")
transcripts = dib.TranscribeJob(
    model=dib.models.uc("main.audio.whisper_small", alias="prod"),
    audio_col="content",
    timestamps=True,
).run(audio, backend="spark", output_col="transcript")
```

## 5. Long runs: checkpoint and resume

```python
out = job.run(
    spark_df,
    backend="spark",
    checkpoint="/Volumes/main/ml/checkpoints/reviews",
    id_col="review_id",
)
```

If the cluster dies, run the same line again: finished rows are not sent twice. See
[Checkpoints and Dedupe](Checkpoints-and-Dedupe).

Next: [Concepts](Concepts).
