<div align="center">

<a href="https://seaworthy-app.duckdns.org">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="images/home-night.png">
<img src="images/home-day.png" alt="The Seaworthy home page: a cargo ship loaded with Docker, Terraform, Kubernetes and CI/CD containers, waiting for your model" width="100%">
</picture>
</a>

# Seaworthy

**Your ML project works on your laptop. Seaworthy helps you put it online.**

[![Open the app](https://img.shields.io/badge/Open_the_app-seaworthy--app.duckdns.org-ff8466?style=for-the-badge)](https://seaworthy-app.duckdns.org)

![Python projects](https://img.shields.io/badge/for-Python_projects-1b666c)
![Price](https://img.shields.io/badge/price-free%2C_with_limits-92d6c2)
![Source](https://img.shields.io/badge/source_code-private-48656a)

[Tour](#a-quick-tour) · [Try it](#try-it-in-3-steps) · [What you get](#what-you-get) · [Benchmark](#benchmark) · [How it works](#how-it-works) · [Safety](#is-my-code-safe) · [Quiz](#test-yourself) · [Questions](#questions) · [Contact](#contact)

</div>

| Live now | |
| --- | --- |
| **Web address** | **https://seaworthy-app.duckdns.org** |
| **Public IP** | `52.65.104.8` (AWS, Sydney). Use the web address to open the site: the security certificate belongs to the name, not to the number. |

## A quick tour

<a href="https://seaworthy-app.duckdns.org"><img src="images/tour.gif" alt="Scrolling through the Seaworthy website, from the ship on the water down to the sea floor and back up" width="100%"></a>

## Try it in 3 steps

1. **[Sign up](https://seaworthy-app.duckdns.org/signup)** and press the link in the email we send you.
2. **Share your project:** a GitHub link, a folder, or a single notebook.
3. **Download the finished project,** or let Seaworthy open a pull request in your repo.

No project ready? [Start with a lesson](https://seaworthy-app.duckdns.org/learn).

## What you get

<picture>
<source media="(prefers-color-scheme: dark)" srcset="images/result-night.png">
<img src="images/result-day.png" alt="A result page. It says the project is ready to run and that one thing needs you: the app fills 23 of the model's 36 features with 0" width="100%">
</picture>

<sub>An example. The files and the warning come from a real project. The text in the Help box is sample text.</sub>

Press a line to open it:

<details>
<summary><b>Clean code and a training pipeline</b></summary>
<br>

Your notebook becomes normal Python files. If you train a model, you also get a DVC pipeline (`dvc.yaml`, `params.yaml`), so anyone can repeat the training with one command.

</details>
<details>
<summary><b>Packages and tests</b></summary>
<br>

`pyproject.toml` lists the packages for Poetry, and `tests/` holds tests that run without your data or keys.

</details>
<details>
<summary><b>Docker</b></summary>
<br>

`Dockerfile`, `docker-compose.yml` and `Caddyfile`. Your app runs in a box that works the same everywhere, with HTTPS in front of it.

</details>
<details>
<summary><b>Automatic testing and deployment</b></summary>
<br>

GitHub Actions files check every push and can update your server. A `Jenkinsfile` is there too, if you prefer Jenkins.

</details>
<details>
<summary><b>Server files</b></summary>
<br>

Terraform files create a server on AWS. Kubernetes files are ready when you need them.

</details>
<details>
<summary><b>A guide made for your project</b></summary>
<br>

Every step has the exact command for Mac, Linux or Windows, says what you should see, and has help next to it.

<picture>
<source media="(prefers-color-scheme: dark)" srcset="images/online-night.png">
<img src="images/online-day.png" alt="The Put it online tab, with three stages: test on GitHub, make the server, go live" width="100%">
</picture>

</details>

## Benchmark

Small, and honest. Failures stay in.

Seaworthy first makes a standard setup with fixed rules. After that, AI reads the code and improves it. This test covers **only the first part, with the AI off**. The repos are public projects by other people.

| What we checked | 20 new repos, first run | First 17 repos, before the fixes | First 17 repos, after the fixes |
| --- | --- | --- | --- |
| Right kind of project found | **19 of 20** | 15 of 17 | 17 of 17 |
| Right start file found, for repos with an app | **12 of 13** | 8 of 11 | 11 of 11 |
| Warnings that were real | **14 of 15** | 14 of 15 | 14 of 14 |
| Made files pass our file checks | **16 of 20** | 17 of 17 | 17 of 17 |

**The 20 new repos are the honest score.** We used the first 17 to improve the rules, so a perfect score there proves little. For the new ones, we wrote down the right answers first and then ran Seaworthy once.

<details>
<summary><b>What went wrong on the new repos</b></summary>
<br>

- **Project type, 1 wrong.** A repo with two unrelated notebooks was called deep learning because of the smaller one.
- **Start file, 1 wrong.** It chose a file that only defines the server, and never starts it.
- **False warning, 1.** A made-up sample key in a README looked like a real one.
- **File checks, 4 failed.** Two setups had an empty package list, one pointed to a start file that was not there, and one kept a risky install command from the author's README.

We have changed the rules for the first three. The four file check problems are not fixed yet.

</details>

This does **not** show that the projects run. We only read the code of these repos. We did not install or start it.

**[Every result](benchmarks/setup-results.csv)** · **[How we test](benchmarks/how-we-tested.md)**

## How it works

<picture>
<source media="(prefers-color-scheme: dark)" srcset="images/flow-night.png">
<img src="images/flow-day.png" alt="You share a repo, folder or notebook. Seaworthy reads the code, builds the missing files and checks them, repairing what it finds. You download the project, or it opens a pull request with a real build on GitHub, which you read and merge." width="100%">
</picture>

It tries fixes a few times, not forever. Problems that are left are shown at the top of the result, and anything nobody has built or started is marked **not tested**.

## Is my code safe?

| | |
| --- | --- |
| **Your code is never run by us** | We read it and write new files. The real build runs in your own GitHub. |
| **You stay in charge** | Seaworthy opens a pull request only when you ask, and never merges it. |
| **Keys are filtered** | Common kinds of secret keys are removed before anything is saved or sent. It cannot catch every kind, so never put a real key in your code. |
| **Your GitHub token is not stored** | It is used for one job. |
| **Your data is yours** | You can download everything or delete everything from your account page. |

Your code is sent to OpenAI, because its models do the work. The [privacy page](https://seaworthy-app.duckdns.org/privacy) says what is stored and where.

## Test yourself

Seaworthy also has short lessons on MLOps and LLMOps. Can you answer these? Press a question to see the answer.

<details>
<summary><b>1.</b> Your app works on your laptop, but not on the server. Which tool packs the app together with everything it needs?</summary>
<br>

**Docker.** It puts your app, Python and the packages in one image that runs the same way everywhere.

</details>
<details>
<summary><b>2.</b> Your training file is 2 GB. Should it go into Git?</summary>
<br>

**No.** Git is made for code. DVC keeps a small note in Git and puts the real file in storage, so you can always go back to the data that made a model.

</details>
<details>
<summary><b>3.</b> Your model was good in January and bad in June, but the code did not change. What happened?</summary>
<br>

**Probably data drift.** The new data no longer looks like the data the model learned from. Monitoring shows it early, and retraining can fix it.

</details>

**[Take the lessons](https://seaworthy-app.duckdns.org/learn)**

<picture>
<source media="(prefers-color-scheme: dark)" srcset="images/learn-night.png">
<img src="images/learn-day.png" alt="The Learn page, with a lesson about saving every version of your data" width="100%">
</picture>

## Questions

<details>
<summary><b>Which projects work?</b></summary>
<br>

Python projects: machine learning, deep learning, RAG and LLM apps. A single notebook is enough.

</details>
<details>
<summary><b>Do I need to know Docker or AWS?</b></summary>
<br>

No. Every step is explained in simple words, and you can ask about any step or error.

</details>
<details>
<summary><b>Is it free?</b></summary>
<br>

Seaworthy is free, with limits on how much you can build. The servers you create in your own cloud account can cost money, so set a budget alert there first.

</details>
<details>
<summary><b>What can it not do yet?</b></summary>
<br>

- It does not put the app online for you. You get the files and the steps, and run them on your own accounts.
- It cannot promise that every project will work. AI makes mistakes, so read the result before you use it.
- It cannot add data or a model file that is missing from your project.
- Very large files and repos are read only in part, or refused with a message.
- The server files are made for AWS. Other hosts are only suggestions.

</details>
<details>
<summary><b>How well does it work? Show me numbers.</b></summary>
<br>

With the AI off, on 20 repos it had never seen, it found the right kind of project in 19 of 20 and the right start file in 12 of 13. Four of the 20 setups failed our file checks. We have not yet tested whether finished projects install and run. See the [benchmark](#benchmark).

</details>
<details>
<summary><b>Where is the source code?</b></summary>
<br>

It is private. This repo has only information about Seaworthy: pictures, test results and a place for feedback.

</details>

## Found a bug or have an idea?

**[Open an issue](https://github.com/Harshitraiii2005/Seaworthy/issues/new/choose).** Issues are public, so please do not paste keys or private code.

## Contact

Made by **Harshit Rai**.

[![Email](https://img.shields.io/badge/Email-dev.harshitrai%40gmail.com-1b666c?style=flat-square)](mailto:dev.harshitrai@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-harshitrai20-1b666c?style=flat-square)](https://www.linkedin.com/in/harshitrai20/)
[![Portfolio](https://img.shields.io/badge/Portfolio-open-1b666c?style=flat-square)](https://portfolioo-jet-chi.vercel.app/)

© 2026 Harshit Rai. All rights reserved.
