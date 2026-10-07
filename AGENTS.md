LM Studio management script and application
===========================================

We're working on the one application and helper Bash scripts for the headless "LM Studio" for Linux:

* In the `bin` directory we have a set of helper Bash scripts (tasks scope is `bin`):
  * `llmster` - helper whapper Bash script for `lms` CLI command.
* In the `src` directory we have a little web application for remote management of the headless "LM Studio" using `lms` CLI command (tasks scope is `web`).

## Working agreements

### Main rule

No assumptions - use facts only! Check your assumptions in the internet or ask questions to user.

### Restrictions

* Do not modify source code until asked!
* Do not perform any `git` actions (commit, fetch, pull, push, merge, etc. - everything disabled) until asked.

### Report and plan files

- After each task, create a report or plan file.
- It must contain all relevant detail about the task and the actions completed.
- Location: `tmp/spec/<TASK_SCOPE>/<NUMBER>-<TASK_TYPE>-<SHORT_TASK_NAME>.md`
  - `TASK_SCOPE` — target of the task:
    - `bin` - if task/question related to the Bash scripts in the `bin` directory;
    - `web` - if task/question related to the web app.
  - `NUMBER` — `001`–`999`, zero-padded, incrementing per file (`003` → `004`).
  - `TASK_TYPE` — exactly one of:
    - `changes` — a completed coding task (other than a requested bug fix);
    - `report` — research, discovery or investigation;
    - `plan` — a plan for subsequent actions;
    - `fix` — a user-requested bug fix;
    - `git` - descriptions for the commits or pull requests.
  - `SHORT_TASK_NAME` — ≤64 characters, clearly stating what the file is about.

`tmp/` directory is gitignored. This rule holds until asked otherwise.

**When not to create a plan/report file:** If the prompt says "without report" or "without
plan", or if the question just needs a simple answer with no code changes.

### Clarification

If information needed to complete the task is missing:

1. Add the questions at the end of the report/plan file in a separate "Questions" section.
2. Print a message to the console saying clarification is needed.
3. Take no further action until the questions are answered.

### Test `lms` calls in the `llmster` script

NEVER RUN `lms server`, `lms load` and `lms unload` COMMANDS! Instead `echo` command how it should be executed and check that echoed string matched to expectations, for example:

```bash
    # Start the server with resolved options
    local bind="$LLMSTER_RESOLVED_BIND"
    local port="$LLMSTER_RESOLVED_PORT"
    local cmd="lms server start --bind ${bind} --port ${port}"

    echo "${cmd}" # Check this output and compare with expectations
    echo "PORT = ${port} | HOST = ${bind}" # Or print like this and compare output with expectations
    exit 1000 # Return 1000 to detect debug output

    if lms server start --bind "$bind" --port "$port" >/dev/null 2>&1; then
        # ...
```


## Checking correct syntax of command

As soon in the background we using `lms` console command pleas use `lms help` and `lms help <COMMAND>` to get detailed and correct information about `lms` command usage.

