1. WHY DO WE NEED PREFECT?
- PROBLEMATIC:

an ML workflow is a chain of steps (ingest → clean → train → evaluate → deploy). Running it with plain Python scripts, notebooks works at first, but becomes fragile in production.

- WHAT IS PREFECT AND WHAT IT DOES? :

1. Definition: 

- Prefect is a Python workflow orchestration tool that helps orchestrates all the components of data stack from a central location: "from a central location" means u manage everything from one place only: the Prefect server and its UI. 

- Prefect is opensource (free) + free cloud environment 
- Prefect is built around python 

- It's designed based an what they call a hybrid model which is a way for them to sseperate infrastructure in terms of where you're actually running things and where the code lives 

---> THE DATA ITSELF NEVER ACTUALLY LIVES ON PREFECT SERVERS ! (FOR SECURITY REASONS)

2. WHAT IT DOES: 

It RUNS, SCHEDUELS and MONITORS the pipeline, and HANDLES FAILURES.

HOW ??
  You keep your normal Python code and add decorators:
  - @task = one step (e.g. clean_data)
  - @flow = the whole pipeline, which calls the tasks
-----------------------------------------------------------

- Prefect Solution:
  - A small error kills the script → PREFECT RETRIES THE TASK AUTOMATICALLY (retries=3).
  - Nobody knows it failed →PREFECT CAN SEND A NOTIFICATION (email, Slack...) ONCE SET.
  - Hard to see what happened → THE PREFECT UI SHOWS THE LOGS AND THE STATE OF EACH TASK.
  - Must rerun everything → PREFECT RETRIES ONLY the FAILED TASK, AND CAN CACHE THE RESULTS OF OTHERS.
  - Someone must launch it → PREFECT TUNS IT ON A SCHEDULE (E.G. EVERY NIGHT AT 2 AM).
  ----------------------------------------------------------

1. WITHOUT PREFECT EXAMPLE:

```python
data = download_from_api()     # 5 min
clean = clean_data(data)       # 20 min
model = train(clean)           # 3 hours
upload_to_cloud_storage(model) # 10 sec
```

2. WITH PREFECT EXAMPLE:

<!-- `` = AltGr + Alt -->
     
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

<!-- making a python script like one in md:
     ```python
     script here
 -->
----------------------------------------------------------

3. Prefect is published a PYTHON PACKAGE 
HOW TO INSTALL IT?
---> pip install -U prefect 

4. for mlops work (inluding using prefect):
many ML libraries include compiled files that could be blocked by windows Smart App Control (it blocks programs that microsoft doesn't recognize)
for prefect, it blocks prefect.exe: the small launcher uv created when it installed prefect 

BEST OPTION: USE WSL (Linux inside windows)
command:
 
wsl --install 

     







  


