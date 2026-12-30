1. Code Example:

```python
from prefect import flow, task

@task(retries=3, retry_delay_seconds=30)
def download_from_api(): ...

@task
def clean_data(data): ...

@task
def train(clean): ...

@task(retries=3, retry_delay_seconds=30)
def upload_to_s3(model): ...

@flow
def training_pipeline():
    data = download_from_api()
    clean = clean_data(data)
    model = train(clean)
    upload_to_s3(model)

if __name__ == "__main__":
    training_pipeline.serve(name="nightly-training", cron="0 2 * * *")
```

