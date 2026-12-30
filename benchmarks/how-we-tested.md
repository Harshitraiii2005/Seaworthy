# How we test

There are two tests. They answer different questions, so do not mix their numbers.

| Test | Question | Repos so far | Results |
| --- | --- | --- | --- |
| Standard setup | Do the fixed rules understand a project and make valid files? | 37 | [setup-results.csv](setup-results.csv) |
| Full build | Does the finished project really install, start and build? | 0 | [results.csv](results.csv) |

## Test 1: standard setup, 30 December 2026

**What ran:** the part of Seaworthy that uses fixed rules, with the AI off. In normal use the AI then reads the code and changes these files.

### How we picked the repos

Five GitHub searches, sorted by stars, for repos with 5 to 200 stars. We took the first results of each search, one repo per owner. For the 20 new repos we took the next results of the same searches, and skipped only repos and owners we had already used. No repo was skipped for being hard.

| First 17 | New 20 | Search |
| --- | --- | --- |
| 5 | 6 | `streamlit prediction machine learning language:Python size:<15000 stars:5..200 archived:false` |
| 4 | 4 | `house price OR churn OR diabetes prediction in:name language:"Jupyter Notebook" size:<8000 stars:5..200` |
| 3 | 4 | `rag chatbot pdf langchain in:name,description language:Python size:<15000 stars:5..200` |
| 2 | 3 | `image classification flask OR streamlit deep learning language:Python size:<40000 stars:5..200` |
| 3 | 3 | `openai chatbot streamlit OR fastapi in:name,description language:Python size:<8000 stars:5..200` |

### What we did

1. Ran the first 17 repos and compared the results with the code, read by hand.
2. Changed the rules to fix what went wrong. While doing this we also practised on about 60 other repos.
3. Finished the rules, and only then chose the 20 new repos.
4. Read each new repo and wrote down the right answers **before** running Seaworthy on it.
5. Ran it once. That first run is the score, with its failures.

Every repo was read at the exact commit in the table. The file checks look at YAML, TOML and JSON, workflow safety, dangerous settings, ports and file names, and Python and Terraform syntax. "Pass" means no problem that would block a pull request.

### What went wrong

**First 17 repos, before the fixes**

- **Start file, 3 of 11 wrong.** One pick was a file where the app code was commented out. One was a screen without its logic. One was an older bot that the author no longer recommends.
- **Project type, 2 of 17 wrong.** An unused package made one project look like deep learning. A Caffe project was not recognised.
- **Two-part apps.** In 2 repos with an API and a separate page, only the API was started. After the fixes, both parts are started.
- **One false warning.** Page styling saved by scikit-learn looked like a secret key. It is gone, so the total after the fixes is 14 and not 15.

**20 new repos, first run**

- **Project type, 1 of 20 wrong.** A repo with two unrelated notebooks was called deep learning because of the smaller one.
- **Start file, 1 of 13 wrong.** It chose a file that only defines the server, and it said it was sure. The command in our own written answer was not right either: we found out later that it would start nothing. We still count this as a miss.
- **One false warning.** A made-up sample key in a README looked like a real one.
- **File checks, 4 of 20 failed.** Two setups had an empty package list, one pointed to a start file that was not there, and one kept a risky install command from the author's README.

We have since changed the rules for the first three points. The new repos are now used up as a test: the next honest score needs repos we have not seen.

### What this does not show

- That a project installs, starts or predicts well. No code from these repos was run.
- How well it handles an API with a separate page on new repos. None of the 20 had one.
- A perfect judgement. One reader wrote all the answers, and a few were hard to decide.
- The same score every time. When we repeated the "before" test on the first 17 just before the fixes, project type was 13 of 17, not 15.
- The same tools in every run. The Dockerfile checker (hadolint) ran in the "before" test, but not in the other two.

## Test 2: full builds

Not run yet on other people's repos, so [results.csv](results.csv) has only its column names. These are the rules:

- We give Seaworthy small public Python repos: machine learning, deep learning, RAG and LLM projects.
- Only the first run counts. We do not run a repo again to get a better result.
- Failures stay in the table.
- If something was not tested, its cell stays empty. We never guess a number.
- Other people's code runs only inside a Docker container, with no keys and no access to our own files.
- We do not open pull requests or issues in the repos we test.

## What the columns mean

**setup-results.csv**

| Column | Meaning |
| --- | --- |
| `test` | Which of the three runs: first 17 before the fixes, first 17 after the fixes, or the first run on the 20 new repos |
| `repo`, `commit`, `date` | The project, the exact version of it, and when we tested |
| `type` | The right answer: ML, deep learning, RAG or LLM |
| `files_made` | How many files the setup has |
| `file_checks_pass` | Do the made files pass our checks? yes or no |
| `type_right`, `start_file_right` | Did it find the right one? Empty when the repo has no web app to start |
| `real_warnings`, `false_warnings` | How many warnings were true, and how many were not |
| `notes` | Mostly why something failed |

**results.csv**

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
