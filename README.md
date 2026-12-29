# Seaworthy

Get your ML project online.

**Website:** Coming soon

![The Seaworthy home page](images/home.png)

## What goes in and what comes out

| You give | You get |
| --- | --- |
| A GitHub link, a folder, or one notebook | A complete project as a zip, or as a pull request in your own repo |

The project you get back has:

- your code, with the parts around it that were missing
- a list of the packages it needs
- a training pipeline, if your project trains a model
- tests
- a Docker image recipe
- files for automatic testing and deployment
- files to create a server on AWS
- a guide with each step and each command, in order

It works with Python projects: machine learning, deep learning, RAG and LLM apps.

![Seaworthy building a project](images/building.png)

![The result page](images/result.png)

This is a real run on a small test notebook. It stopped at the spending limit we had set, so the page shows 3 problems that were left to fix.

There are also short lessons on MLOps and LLMOps.

![The Learn page](images/learn.png)

## Benchmark

**Repos tested so far: 0.**

We have not run the benchmark yet, so there are no results to show. When we do, every result will be in [results.csv](benchmarks/results.csv), and failures will stay in it. [How we test](benchmarks/how-we-tested.md) explains the rules.

## How it works

![What goes in, build, check, real test, zip](images/architecture.svg)

1. **You share your project.** Seaworthy reads the code. For data files, it reads only the column names. For small saved models, it reads only the feature names.
2. **Build.** AI and ready-made templates write the files that are missing.
3. **Check.** Seaworthy looks for things that would break, tries to fix them, and checks again. Problems that are left are shown at the top of the result.
4. **Real test.** If your project is on GitHub and you ask for it, Seaworthy opens a pull request and GitHub builds and starts the app. You decide when to merge.
5. **Zip.** You download the complete project.

Your code is sent to OpenAI to do this work. Common types of secret keys are removed first.

## What it cannot do yet

- It works only with Python projects.
- It does not put the app online for you. You get the files and the steps, and you run them on your own accounts.
- It cannot promise that every project will work. AI makes mistakes, so read the result before you use it.
- Without the real test on GitHub, nobody has built or started the Docker image yet.
- Very large repos are read only in part.
- It cannot add a model file or data that is missing from your project.
- The server files are made for AWS. Other hosts are only suggestions.
- Servers and hosting can cost money.

## The source code is private

This repo has only information about Seaworthy: pictures, test results and a place for feedback. The source code is not here.

Found a bug or have an idea? [Open an issue](https://github.com/Harshitraiii2005/Seaworthy/issues/new/choose). Issues are public, so please do not paste keys or private code.

## Contact

Made by Harshit Rai.

- Email: [dev.harshitrai@gmail.com](mailto:dev.harshitrai@gmail.com)
- LinkedIn: [harshitrai20](https://www.linkedin.com/in/harshitrai20/)
- Portfolio: [portfolioo-jet-chi.vercel.app](https://portfolioo-jet-chi.vercel.app/)

© 2026 Harshit Rai. All rights reserved.
