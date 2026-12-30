1. Check prefect version 
---> prefect version

2. Run prefect server
---> prefect server start

It runs:

The UI, a web page at http://127.0.0.1:4200 where you see your flows, logs and schedules.
The API, which your Python scripts use to report what they're doing (running, completed, failed...).
The scheduler, which creates the scheduled runs, e.g. every night at 2 AM. The server doesn't run your code itself: a separate process does, such as a script using .serve().