# How we test

**Nothing has been tested yet.** `results.csv` has only its column names. This page says how the test will be done, and we will add the exact commands and the computer when it has run.

## Rules

- We give Seaworthy small public Python repos: machine learning, deep learning, RAG and LLM projects.
- Only the first run counts. We do not run a repo again to get a better result.
- Failures stay in the table.
- If something was not tested, its cell stays empty. We never guess a number.
- Other people's code runs only inside a Docker container, with no keys and no access to our own files.
- We do not open pull requests or issues in the repos we test.

## What the columns mean

| Column | Meaning |
| --- | --- |
| `repo`, `commit` | The project, and the exact version of it |
| `type` | ML, deep learning, RAG or LLM |
| `date`, `seaworthy_version` | When we tested, and with which version |
| `installs` | Do the packages install? yes or no |
| `tests_pass` | Do the tests pass? yes or no |
| `app_starts` | Does the app start and answer? yes or no |
| `docker_builds` | Does the Docker image build? yes or no |
| `problems_found` | How many real problems Seaworthy reported |
| `false_alarms` | How many reported problems were not real |
| `minutes`, `cost_usd` | How long the build took, and what the AI cost |
| `notes` | Anything else worth knowing, mostly why something failed |

## Commands

Not run yet.

## Computer

Not run yet.
