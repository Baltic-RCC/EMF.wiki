# Logging Principles

## Logging setup

Each module needs to have logger initiated

```python
import logging

logger = logging.getLogger(__main__)
```



## Business process monitoring

To be able to follow business process following fields must be added to log entries

- process_id:
	- persistent in time and fixed in settings
	- Definition: Process is the root structure and common denominator for configuration activity
	- Example: CGM Creation

- run_id:
	- persistent in time and fixed in settings
	- Example: D-1
	- Purpose: Aggregate all logs pertaining to a run within a process

- job_id:
	- generated on the go, UUID4.
	- Definition: Job is a concrete instance of a run.
	- Example: D-1 run for a given day is a job.
	- Purpose: Aggregate all logs pertaining to an instance of a run of a specific period

- task_id:
	- generated on the go, UUID4.
	- Example: All activity for a single Scenario Time within a given job is a task
	- Purpose: Get all logs for a specific task
``