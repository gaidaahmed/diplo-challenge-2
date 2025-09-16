# DiploTools – Case Study Submission (Challenge 2)

## Overview
This solution implements **Challenge 2: Run a command 10 times per day at randomized times**.  
The design focuses on **reliability, observability, and extensibility**, key aspects of SRE/DevOps.

---

## How it works

1. **Cron (daily at 00:01)**  
   Runs `schedule_today.py`, which schedules 10 randomized runs for the day using `at`.

2. **schedule_today.py**  
   - Picks 10 random times within the day.  
   - Uses `at` to schedule `runner.py` at those times.

3. **runner.py**  
   - Executes the target command (`TARGET_CMD`, default: `python3 target_task.py`).  
   - Creates a unique log file in `/var/log/dev-challenge/`.  
   - Retries up to 2 times if the command fails.  
   - Sends optional notifications (Email via SMTP or iPhone push via Pushover).

4. **notify.py**  
   Provides helper functions for email or push notifications.

5. **target_task.py**  
   Example script (simulates real workload).

---

## Logs
- Each run creates a log file:  
  `/var/log/dev-challenge/run-YYYYmmdd-HHMMSS-<pid>-<uuid>.log`
- Example content:
