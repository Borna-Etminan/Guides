# Git & GitHub for Data Science Projects

![GitHub Logo](https://github.githubassets.com/images/modules/logos_page/GitHub-Mark.png)

A beginner-friendly, hands-on guide to Git, GitHub, Markdown, version control, and collaboration for Data Science and Machine Learning projects.

This guide explains how to organize a Data Science project, track changes, document your work, collaborate with others, and build a professional portfolio. It also introduces a practical workflow for using Kaggle Notebooks and GitHub together.

---

## Table of Contents

- [Learning Objectives](#learning-objectives)
- [Prerequisites](#prerequisites)
- [Introduction](#introduction)
- [Git and GitHub: What's the Difference?](#git-and-github-whats-the-difference)
- [GitHub Accounts](#github-accounts)
  - [Creating an Account](#creating-an-account)
  - [Repositories](#repositories)
  - [Organizing a Data Science Repository](#organizing-a-data-science-repository)
  - [Licenses](#licenses)
  - [The `.gitignore` File](#the-gitignore-file)
  - [The `README.md` File](#the-readmemd-file)
- [Markdown](#markdown)
- [Writing Your Data Science Portfolio on GitHub](#writing-your-data-science-portfolio-on-github)
- [GitHub Desktop](#github-desktop)
- [GitHub Organizations](#github-organizations)
- [GitHub Pages](#github-pages)
- [GitHub Issues](#github-issues)
- [Branches](#branches)
- [Pull Requests](#pull-requests)
- [Merge](#merge)
- [Fork](#fork)
- [A Practical Data Science Workflow](#a-practical-data-science-workflow)
  - [Creating a Project Repository](#creating-a-project-repository)
  - [Connecting a Local Project to GitHub](#connecting-a-local-project-to-github)
  - [Tracking Changes](#tracking-changes)
  - [Working with Jupyter Notebooks](#working-with-jupyter-notebooks)
  - [Managing Datasets and Output Files](#managing-datasets-and-output-files)
- [Using Kaggle and GitHub Together](#using-kaggle-and-github-together)
- [Common Git Commands](#common-git-commands)
- [Exercises](#exercises)
- [Common Mistakes](#common-mistakes)
- [Conclusion](#conclusion)
- [Useful Resources](#useful-resources)

---

# Learning Objectives

By the end of this guide, you should be able to:

- Explain the difference between Git and GitHub.
- Create a GitHub repository for a Data Science project.
- Organize notebooks, source code, documentation, and experiment outputs.
- Write clear Markdown documentation and a useful `README.md` file.
- Track changes with commits and branches.
- Collaborate through issues, pull requests, and forks.
- Understand how to manage datasets, large files, and sensitive information.
- Save and share reproducible work with Kaggle Notebooks.
- Build a portfolio that connects your Kaggle work with your GitHub projects.

The goal is not only to learn GitHub features, but also to use them in a realistic Data Science workflow.

# Prerequisites

You do not need advanced programming knowledge to follow this guide.

It is helpful to have:

- A basic understanding of files and folders.
- Some familiarity with Python.
- A Kaggle account for the Kaggle-specific sections.
- A GitHub account, which you will create in this guide.
- A text editor such as [Visual Studio Code](https://code.visualstudio.com/) (optional).

You can read the introductory sections without installing Git. The practical workflow later in this guide uses Git and GitHub Desktop or the command line.

---

# Introduction

To understand how a technology works and why it exists, we should first understand the problem it was designed to solve.

When Linus Torvalds was developing the Linux kernel, managing contributions and tracking changes across a large, distributed development team became increasingly challenging. In 2005, he created **Git**, a distributed version control system designed to make tracking changes, managing branches, and collaborating on software projects more efficient.

For a more detailed introduction to Git, check out the [Git Guide](https://github.com/Borna-Etminan/Guides/tree/main/Git%20Guide).

GitHub was launched in 2008 as a platform built around Git. It made it easier for developers to host repositories online, contribute to open-source projects, review code, collaborate with teams, and showcase their work.

Today, GitHub is much more than a place to store code. It is a platform for collaboration, open-source development, project management, and professional networking.

These tools are also useful in Data Science. A typical project may contain Python scripts, Jupyter Notebooks, datasets, visualizations, configuration files, and documentation. As a project grows, it becomes difficult to remember why a change was made, reproduce an earlier result, or collaborate without overwriting someone else's work.

Version control helps solve these problems. It records the history of your project, makes changes easier to review, and provides a structured way to work with other people.

# Git and GitHub: What's the Difference?

**Git** is a version control system. It runs on your computer and records changes to files in a repository.

**GitHub** is an online platform that hosts Git repositories and provides tools for collaboration, code review, project management, and sharing.

| Git | GitHub |
|---|---|
| A version control system | A hosting and collaboration platform |
| Can run locally on your computer | Provides remote repositories online |
| Tracks changes and commits | Displays project history and supports collaboration |
| Supports branches and merges | Provides pull requests and repository discussions |

A simple way to think about it is:

- **Git** records the history of your project.
- **GitHub** makes that project easier to store, share, review, and maintain with others.

You can use Git without GitHub. However, GitHub is a convenient place to publish your repositories and collaborate with the Data Science community.

---

# GitHub Accounts

A GitHub account gives you access to repositories, collaboration tools, issue tracking, and other platform features.

## Creating an Account

Follow these steps to create your account:

1. Visit [GitHub](https://github.com/) and click **Sign up**.
2. Enter your email address and create a strong password.
3. Choose your username carefully because it becomes part of your public profile URL:

   `https://github.com/your-username`

4. Complete the verification process.
5. Open your profile at `https://github.com/your-username` and click **Edit profile**.
6. Add a profile picture, display name, bio, and other relevant information.
7. If applicable, include your university, organization, personal website, Kaggle profile, or LinkedIn page.

> **Tip:** Choose a professional username that is easy to remember and suitable for your future career.

A GitHub profile can become an important part of your technical portfolio. Keep it accurate and make sure that the projects you highlight are projects you can explain.

## Repositories

A **repository (Repo)** is a place where a project and its associated files are stored and tracked.

A repository can contain source code, Jupyter Notebooks, documentation, images, configuration files, and other project resources. Git tracks changes to files, while GitHub hosts the repository online and provides collaboration tools.

Repositories can be public or private:

- **Public:** Anyone can view the repository.
- **Private:** Access is restricted to authorized users.

You can create a repository for a personal project, a university assignment, a Kaggle analysis, a competition solution, an open-source contribution, or your professional portfolio.

### Creating a Repository

1. Sign in to GitHub.
2. Click the `+` icon and select **New repository**.
3. Enter a repository name and an optional description.
4. Choose whether the repository should be public or private.
5. Optionally, initialize it with a `README.md`, a `.gitignore` template, or a license.
6. Click **Create repository**.

### Organizing a Data Science Repository

A well-organized repository helps other people understand your project without having to inspect every file.

A simple project structure could look like this:

```text
customer-churn-analysis/
│
├── data/
│   └── README.md
│
├── notebooks/
│   ├── 01_data_exploration.ipynb
│   └── 02_model_training.ipynb
│
├── src/
│   ├── data_preprocessing.py
│   └── train.py
│
├── images/
│   └── feature_importance.png
│
├── outputs/
│
├── .gitignore
├── README.md
├── requirements.txt
└── LICENSE
```

The exact structure depends on the size and purpose of the project. A small project does not need every folder shown above.

Common folders include:

- **`data/`:** Information about the dataset or small, permitted data files.
- **`notebooks/`:** Jupyter Notebooks used for exploration, visualization, and experiments.
- **`src/`:** Reusable Python scripts and project functions.
- **`images/`:** Charts, screenshots, and other visual resources.
- **`outputs/`:** Generated files such as reports or model predictions.

> **Important:** Do not upload a dataset just because you downloaded it. Check its license, privacy requirements, and sharing restrictions first. In many projects, it is better to provide a link and instructions for obtaining the data.

### Licenses

A license explains how other people are allowed to use, modify, distribute, and share your project's code.

Choosing a license is important, especially for open-source projects, because making a repository public does not automatically grant permission to reuse its contents.

Here are three common options:

#### MIT License

The MIT License is a permissive open-source license. It allows people to use, modify, distribute, and include your code in other projects, including commercial projects, provided they preserve the required copyright and license notices.

It is a popular choice for personal projects and open-source libraries.

#### Apache License 2.0

The Apache License 2.0 is another permissive open-source license. Like the MIT License, it allows broad reuse and redistribution.

It also includes explicit provisions related to patent rights and requires preservation of certain notices.

This can be a good choice for projects where clear patent terms are important.

#### No License

If you do not provide a license, your code is generally subject to the default copyright protections that apply to it.

Other people can view a public repository, but they do not automatically receive permission to copy, modify, distribute, or use its code.

> **Recommendation:** If you want others to use and contribute to your open-source project, choose an appropriate license. Read its terms before publishing.

For more information, visit [Choose a License](https://choosealicense.com/).

#### Code License vs. Dataset License

A Data Science project may use code and data from different sources. These materials do not necessarily share the same license.

For example:

- Your Python code may use an MIT License.
- A dataset may have a separate license with different conditions.
- A competition dataset may be subject to competition-specific rules.

A license for your code does not give you permission to redistribute a dataset. Always check the original dataset page and its terms before copying data into another repository or publishing it.

### The `.gitignore` File

The `.gitignore` file tells Git which untracked files and directories it should ignore.

During Data Science development, many files are generated automatically or contain information that should not be included in the repository. Examples include temporary files, Python cache files, virtual environments, local configuration files, large datasets, and model artifacts.

A `.gitignore` file helps prevent these files from being accidentally added to version control.

#### Example

```gitignore
# Python cache
__pycache__/
*.py[cod]

# Jupyter Notebook checkpoints
.ipynb_checkpoints/

# Virtual environments
.venv/
venv/

# Environment variables and local secrets
.env
.env.*

# Local editor settings
.vscode/

# Operating system files
.DS_Store
Thumbs.db

# Generated outputs
outputs/
*.log

# Local data files (review these patterns before using)
data/raw/
```

#### Common `.gitignore` Patterns

| Pattern | Meaning |
|---|---|
| `file.txt` | Ignore a file matching this path or name |
| `*.log` | Ignore files ending in `.log` |
| `temp/` | Ignore a directory named `temp` |
| `!important.log` | Exclude a matching file from the ignore rules |
| `/config.json` | Ignore `config.json` at the repository root |
| `**/cache/` | Ignore directories named `cache` at any depth |

#### Important Notes

- Git ignores matching files that are not already tracked.
- Adding a file to `.gitignore` does not automatically remove it from Git if it has already been committed.
- Never commit passwords, API keys, access tokens, or other secrets.
- Do not ignore every CSV file automatically. Some small, permitted example datasets may be essential to reproduce a tutorial.
- Large datasets and model files are often better stored in an appropriate data hosting service rather than directly in Git.
- If a sensitive file has already been pushed, simply ignoring it is not enough. Remove the exposed secret from the relevant service and rotate or revoke it immediately.

You can find useful templates in [GitHub's gitignore repository](https://github.com/github/gitignore).

### The `README.md` File

A `README.md` file introduces your repository and explains what the project does.

It is usually displayed automatically on the repository's main page, making it one of the first things visitors see.

A good Data Science README may include:

- Project title and a short description.
- The problem or question being investigated.
- Dataset source and license information.
- Main steps in the analysis.
- Libraries and tools used.
- Instructions for running the project.
- Important results and visualizations.
- Model evaluation metrics, when applicable.
- Links to the Kaggle Notebook and related resources.
- License and contribution information.

The `.md` extension stands for Markdown, a lightweight markup language used to format text.

A clear README helps other developers understand your project quickly and makes your repository more professional.

#### Example README Structure

```markdown
# Customer Churn Analysis

## Overview
This project explores customer churn and builds a baseline
machine learning model to identify customers who may leave.

## Dataset
The dataset source and its license are described here:
[Dataset link](https://example.com)

## Project Structure
- `notebooks/`: Data exploration and model experiments
- `src/`: Reusable Python code
- `images/`: Project visualizations

## Methods
- Data cleaning
- Exploratory Data Analysis
- Feature preparation
- Model training and evaluation

## Results
Add the main findings and evaluation metrics here.

## How to Run
1. Install the required packages.
2. Download or attach the dataset.
3. Run the notebooks in order.

## Related Work
- Kaggle Notebook: [Add your notebook link]
```

Replace the example links and descriptions with the actual information from your project. Do not claim results that your notebook has not produced.

---

# Markdown

Markdown is a lightweight markup language created by John Gruber, with contributions from Aaron Swartz, and first released in 2004.

Its goal is to make writing formatted text simple and readable without requiring lengthy HTML tags. Markdown can be converted into HTML and is widely used for documentation, README files, issues, pull requests, and technical writing.

GitHub supports its own extended version of Markdown, commonly known as **GitHub Flavored Markdown (GFM)**. Kaggle Notebooks also use Markdown cells to explain code, describe analysis, and present results.

## Basic Markdown Syntax

### 1. Headings

Use `#` to create headings. The number of `#` symbols determines the heading level.

```markdown
# Heading 1
## Heading 2
### Heading 3
#### Heading 4
##### Heading 5
###### Heading 6
```

Use headings in a logical order to organize your documentation and make long notebooks easier to navigate.

### 2. Text Formatting

**Bold text:**

```markdown
**This text is bold**
__This text is also bold__
```

*Italic text:*

```markdown
*This text is italic*
_This text is also italic_
```

***Bold and italic text:***

```markdown
***This text is bold and italic***
```

~~Strikethrough text:~~

```markdown
~~This text is crossed out~~
```

### 3. Links

Use the following syntax to create a hyperlink:

```markdown
[GitHub](https://github.com/)
```

You can also link to a specific section of the same document:

```markdown
[Go to Introduction](#introduction)
```

In a Kaggle Notebook, links are useful for citing dataset pages, documentation, research papers, and related notebooks.

### 4. Images

Use an exclamation mark followed by the alternative text and the image URL:

```markdown
![GitHub Logo](https://github.githubassets.com/images/modules/logos_page/GitHub-Mark.png)
```

The alternative text describes the image if it cannot be displayed and improves accessibility.

You can also link an image to another page:

```markdown
[![GitHub Logo](https://github.githubassets.com/images/modules/logos_page/GitHub-Mark.png)](https://github.com/)
```

When adding charts to a tutorial, make sure that the visualization supports the explanation and has readable labels.

### 5. Lists

#### Unordered Lists

Use `-`, `*`, or `+` to create unordered lists.

```markdown
- First item
- Second item
- Third item
```

#### Ordered Lists

Use numbers followed by periods:

```markdown
1. First item
2. Second item
3. Third item
```

#### Nested Lists

Indent nested items beneath their parent items:

```markdown
- Programming Languages
  - Python
  - R
  - SQL
- Tools
  - Git
  - GitHub
  - Kaggle
```

### 6. Horizontal Rules

Use three or more hyphens, asterisks, or underscores to create a horizontal line.

```markdown
---
```

This is useful for separating major sections of a document.

### 7. Blockquotes

Use `>` to highlight quotations, notes, or important information.

```markdown
> This is a note.
>
> It can contain multiple paragraphs.
```

### 8. Inline Code and Code Blocks

Use single backticks for inline code:

```markdown
Use `git status` to check your working tree.
```

Use three backticks to create a code block:

````markdown
```python
print("Hello, Data Science!")
```
````

You can specify a language after the opening backticks to enable syntax highlighting.

For example:

````markdown
```python
import pandas as pd

df = pd.read_csv("data.csv")
df.head()
```
````

### 9. Tables

Use pipes (`|`) to separate columns and hyphens (`-`) to define the header row.

```markdown
| Name | Tool | Purpose |
|---|---|---|
| Notebook | Kaggle | Analysis |
| Repository | GitHub | Version control |
| DataFrame | pandas | Data manipulation |
```

You can also align columns:

```markdown
| Left | Center | Right |
|:---|:---:|---:|
| A | B | C |
| D | E | F |
```

### 10. Task Lists

GitHub supports task lists in issues, pull requests, and Markdown documents.

```markdown
- [x] Create a GitHub account
- [x] Create a project repository
- [ ] Add a project README
- [ ] Publish a Kaggle Notebook
```

`[x]` represents a completed task, while `[ ]` represents an incomplete task.

### 11. Escaping Special Characters

If you want to display a Markdown character instead of using it as formatting syntax, place a backslash before it.

```markdown
\*This text will not be italicized\*
```

This is useful when documenting Markdown syntax itself.

### 12. HTML in Markdown

Some Markdown environments allow certain HTML elements inside Markdown documents.

For example:

```html
<p align="center">
  <strong>Welcome to my Data Science project!</strong>
</p>
```

However, not every HTML element or attribute is supported in every platform. Platforms may sanitize rendered HTML for security.

**Tip:** Prefer standard Markdown whenever possible because it is easier to read, maintain, and reuse.

For more information, visit the [GitHub Flavored Markdown documentation](https://github.github.com/gfm/).

![Markdown Syntax Examples](https://raw.githubusercontent.com/Borna-Etminan/Guides/main/Github%20Guide/assets/1.png)

---

# Writing Your Data Science Portfolio on GitHub

GitHub allows you to create a personal profile README that appears directly on your profile page.

This is a useful way to introduce yourself, highlight your technical skills, showcase projects, and provide professional contact information.

For Data Science learners, a portfolio can also connect code repositories with Kaggle Notebooks, datasets, competitions, and public analysis.

## Creating a Profile README

1. Create a new repository.
2. Name the repository exactly the same as your GitHub username.
3. Make sure the repository is public.
4. Add a `README.md` file.
5. Write your introduction, skills, projects, achievements, and contact information.
6. Commit your changes and visit your GitHub profile.

When the repository name matches your username, GitHub displays its README on your profile page.

For example, if your username is `example-user`, your repository should be named `example-user`.

## Recommended Portfolio Structure

### 1. Introduction

Introduce yourself briefly.

Include your professional interests, current role or education, and the kind of work you enjoy.

### 2. Skills

Organize your skills into meaningful categories.

- **Programming Languages:** Python, R, SQL
- **Data Analysis:** pandas, NumPy
- **Data Visualization:** Matplotlib, Seaborn, Plotly
- **Machine Learning:** scikit-learn, XGBoost
- **Tools and Platforms:** Git, GitHub, Kaggle, Jupyter

Only include technologies and skills you can reasonably demonstrate.

### 3. Certificates and Achievements

List relevant certificates, awards, courses, and other achievements.

Whenever possible, link directly to the certificate or its official verification page.

### 4. Projects and Notebooks

Showcase projects that demonstrate your abilities.

For each project, include:

- Project name and a short description.
- The question or problem you investigated.
- Dataset source.
- Technologies and methods used.
- Main findings or evaluation metrics.
- Link to the GitHub repository.
- Link to the Kaggle Notebook, if available.

Prioritize complete, well-explained projects over a long list of unfinished repositories.

### 5. Contact Information

Add professional ways for people to contact you, such as:

- Email
- LinkedIn
- Personal website
- Kaggle profile
- Other relevant professional profiles

Avoid publishing sensitive personal information.

> **Tip:** Keep your profile README concise, organized, and up to date. Your strongest projects and most relevant skills should be easy to find.

![GitHub Profile README Example](https://raw.githubusercontent.com/Borna-Etminan/Guides/main/Github%20Guide/assets/2.png)

---

# GitHub Desktop

[GitHub Desktop](https://desktop.github.com/) is a graphical application that makes it easier to work with Git repositories without relying entirely on command-line commands.

It provides a visual interface for reviewing changes, creating commits, managing branches, and synchronizing your local work with GitHub.

## Installing GitHub Desktop

1. Download the application from the [official website](https://desktop.github.com/).
2. Install and open it.
3. Sign in with your GitHub account.
4. Clone an existing repository or create a new one.

## Cloning a Repository

To download an existing GitHub repository to your computer:

1. Open GitHub Desktop.
2. Select **File → Clone Repository**.
3. Choose a repository from your GitHub account or enter its URL.
4. Select the local directory where you want to save it.
5. Click **Clone**.

Cloning downloads the repository and its Git history to your computer, allowing you to work on it locally.

## Making and Publishing Changes

After cloning a repository:

1. Open the repository's local folder in your preferred editor, such as Visual Studio Code.
2. Create, edit, or delete files as needed.
3. Return to GitHub Desktop to review the changes.
4. Enter a short, descriptive commit message.
5. Click **Commit to main** or commit to your current branch.
6. Click **Push origin** to upload your local commits to GitHub.

If you have not pushed your changes before, the application may show **Publish repository** or another publishing-related option instead.

![GitHub Desktop Publishing Changes](https://raw.githubusercontent.com/Borna-Etminan/Guides/main/Github%20Guide/assets/3.png)

## Understanding the Main Terms

### Clone

Downloads a repository from a remote location to your computer, including its Git history.

### Commit

Records a snapshot of the staged changes in your local Git repository.

A commit is similar to saving a meaningful checkpoint in your project's history.

### Push

Uploads your local commits to a remote repository, such as the one hosted on GitHub.

### Pull

Downloads new commits from a remote repository and integrates them into your current local branch.

> **Important:** A commit does not automatically upload your changes to GitHub. You generally need to push your commits to publish them to the remote repository.

![GitHub Desktop Clone Commit and Push Workflow](https://raw.githubusercontent.com/Borna-Etminan/Guides/main/Github%20Guide/assets/4.jpg)

---

# GitHub Organizations

A GitHub Organization is a shared account structure designed for companies, startups, educational groups, and development teams.

Organizations make it easier to manage repositories, control access, assign responsibilities, and collaborate across multiple projects.

## Creating an Organization

1. Sign in to GitHub.
2. Open your account menu and navigate to the organization creation option in GitHub's settings.
3. Choose **New organization**.
4. Select an appropriate plan.
5. Enter the required organization details.
6. Invite team members and configure repository access.

You can start with a free plan when its available features meet your needs.

## Organization Roles

Organization roles determine what members can do within the organization.

Common roles include:

- **Owner:** Has administrative control over the organization and its settings.
- **Member:** Has standard organization membership and access to resources according to assigned permissions.
- **Outside Collaborator:** Can be granted access to specific repositories without becoming an organization member.

Additional roles and permissions may be available depending on the organization's configuration and GitHub plan.

Always grant people only the permissions they need.

## Creating an Organization Profile README

You can display a README on an organization's public profile.

Follow these steps:

1. Create a public repository named `.github` within the organization.
2. Inside that repository, create a directory named `profile`.
3. Add a `README.md` file inside the `profile` directory.
4. Write an introduction to the organization, its goals, projects, and contribution guidelines.

The resulting structure should look like this:

```text
.github/
└── profile/
    └── README.md
```

GitHub can display this README on the organization's profile page.

![GitHub Organization Profile README Example](https://raw.githubusercontent.com/Borna-Etminan/Guides/main/Github%20Guide/assets/5.png)

---

# GitHub Pages

[GitHub Pages](https://pages.github.com/) is a hosting service that allows you to publish static websites directly from a GitHub repository.

It is useful for personal websites, portfolios, project documentation, and landing pages.

GitHub Pages primarily supports static content such as HTML, CSS, and JavaScript. It does not directly run server-side applications such as a conventional PHP or Node.js backend.

## Creating a GitHub Pages Website

1. Create a repository on GitHub.
2. Add your website files, including an `index.html` file.
3. Open the repository's **Settings**.
4. Select **Pages** from the sidebar.
5. Under the build and deployment settings, select the appropriate publishing source, such as a branch and folder, or configure GitHub Actions.
6. Save the settings and wait for the site to be published.

## Understanding GitHub Pages URLs

There are two common types of GitHub Pages websites.

### 1. User or Organization Website

Create a repository named exactly:

```text
your-username.github.io
```

The website will normally be available at:

```text
https://your-username.github.io/
```

Replace `your-username` with your actual GitHub username.

### 2. Project Website

Create a repository with a regular name, such as:

```text
my-project
```

The website will normally be available at:

```text
https://your-username.github.io/my-project/
```

Replace the example username and repository name with your own.

> **Note:** The final URL depends on your GitHub account or organization, repository configuration, and publishing settings. Custom domains are also supported.

GitHub Pages can be useful for publishing a project report or portfolio that links to your Kaggle notebooks and GitHub repositories.

![GitHub Pages Website Example](https://raw.githubusercontent.com/Borna-Etminan/Guides/main/Github%20Guide/assets/6.png)

---

# GitHub Issues

GitHub Issues is a tool for tracking bugs, requesting features, asking questions, and organizing work related to a repository.

Although issues support discussion and comments, they are more than ordinary comments: each issue represents a task or topic that can be assigned, labeled, tracked, and discussed.

## Common Uses

- **Bug Reports:** Describe unexpected behavior or errors.
- **Feature Requests:** Suggest new functionality.
- **Questions:** Ask questions about the project.
- **Task Tracking:** Organize planned work and improvements.

In a Data Science project, issues can be used to track tasks such as:

- Investigating missing values.
- Checking possible data leakage.
- Comparing baseline models.
- Improving feature engineering.
- Updating project documentation.

## Writing a Good Issue

A useful issue should be clear, specific, and easy to reproduce when reporting a bug.

For a bug report, include:

1. **Title:** A short description of the problem.
2. **Description:** Explain what happened.
3. **Steps to Reproduce:** Describe how to reproduce the issue.
4. **Expected Behavior:** Explain what should have happened.
5. **Actual Behavior:** Explain what happened instead.
6. **Environment:** Include relevant operating system, software version, package version, or other details.

For a feature request, describe the problem the feature would solve and explain why it would be useful.

GitHub Issues supports Markdown, so you can use headings, lists, links, code blocks, and task lists to improve readability.

> **Tip:** Be respectful, professional, and specific. A clear issue saves time for everyone involved.

---

# Branches

A branch is an independent line of development within a Git repository.

Branches allow developers to work on new features, fix bugs, or experiment with changes without immediately modifying the main development branch.

The main branch is commonly named `main`, although repositories may use other names.

## Why Use Branches?

Imagine that you are developing a machine learning project. You want to test a new feature engineering method without changing the existing baseline model.

You can create a separate branch, make the changes, compare the results, and merge the changes only when you are satisfied.

A typical workflow might look like this:

```text
main
 ├── experiment/feature-engineering
 └── fix/data-cleaning
```

Each branch can contain its own commits. Once the changes are reviewed and approved, they can be merged into the target branch.

## Creating a Branch

You can create a branch using GitHub Desktop or the command line.

Using the command line:

```bash
git switch -c experiment/feature-engineering
```

This creates a new branch and switches to it.

A branch is not a separate copy of the entire project in the same sense as a fork. It is a separate line of development within the same repository, sharing the repository's underlying Git history.

---

# Pull Requests

A Pull Request (PR) is a request to review and integrate changes from one branch into another.

For example, after testing a new preprocessing method on `experiment/feature-engineering`, you can open a pull request to propose merging it into `main`.

A pull request allows team members to:

- Review code changes.
- Leave comments and suggestions.
- Discuss the proposed implementation.
- Run automated tests and checks.
- Request changes before integration.
- Approve the changes when they are ready.

## Creating a Pull Request

1. Create a branch and make your changes.
2. Commit your changes.
3. Push the branch to GitHub.
4. Open the repository on GitHub.
5. Select **Compare & pull request**, when available, or open the **Pull requests** tab and create a new pull request.
6. Choose the source branch and the target branch.
7. Add a descriptive title and explain the changes.
8. Create the pull request and request a review if needed.

A useful Data Science pull request description can include:

- The experiment or analysis being added.
- The reason for the change.
- The dataset or data version used.
- The evaluation method.
- The results before and after the change.
- Any limitations or assumptions.

> **Important:** Opening a pull request does not automatically merge the changes. The changes must be merged separately by someone with the necessary permissions.

Pull requests are also useful in open-source projects because contributors can propose changes without needing direct write access to the original repository.

---

# Merge

Merging combines changes from one branch into another.

For example, after a pull request has been reviewed and approved, a maintainer may merge the experiment branch into `main`.

```text
Before merging:

main:                         A --- B --- C
experiment/feature-engineering:       \--- D --- E

After merging:

main:                         A --- B --- C --- M
                                           \     /
experiment/feature-engineering:              D --- E
```

This is a simplified illustration of a merge commit. Git can also perform fast-forward merges or use other merge strategies depending on the repository's history and configuration.

## Common Merge Options on GitHub

### Create a Merge Commit

Combines the branches and creates a merge commit that preserves the branching history.

### Squash and Merge

Combines the pull request's commits into a single commit on the target branch.

This can keep the main branch history more compact.

### Rebase and Merge

Replays the pull request's commits onto the target branch without creating a merge commit.

This can produce a linear history, although the resulting commit IDs may differ from the original ones.

The appropriate option depends on the project's workflow and contribution guidelines.

![Git Merge Workflow Diagram](https://raw.githubusercontent.com/Borna-Etminan/Guides/main/Github%20Guide/assets/7.jpeg)

---

# Fork

A fork is a copy of a repository under another GitHub account or organization.

Forking is especially useful when contributing to open-source projects where you do not have permission to push directly to the original repository.

## How Forking Works

Imagine that you want to improve an open-source Data Science project maintained by someone else.

1. Open the original repository on GitHub.
2. Click **Fork**.
3. Choose the destination account or organization.
4. Clone your fork to your computer.
5. Create a branch and make your changes.
6. Commit and push your changes to your fork.
7. Open a pull request proposing that your changes be merged into the original repository.

The workflow can be illustrated as follows:

```text
Original Repository
        |
        | Fork
        v
Your Fork
        |
        | Clone
        v
Your Local Computer
        |
        | Edit, Commit, Push
        v
Your Fork on GitHub
        |
        | Pull Request
        v
Original Repository
```

## Branch vs. Fork

| Feature | Branch | Fork |
|---|---|---|
| Location | Inside the same repository | A separate repository under another account or organization |
| Typical use | Team development and feature work | Contributing to projects you do not control |
| Direct repository access required | Usually requires suitable access to push changes | You can generally fork a public repository without write access |
| Independent repository permissions | No | Yes |
| Pull requests | Can be opened between branches | Can be opened from your fork to the original repository |

A fork is a separate repository, but it is not necessarily a permanent or automatically synchronized copy. You may need to fetch changes from the original repository to keep your fork up to date.

> **Important:** You do not need to be a member of a project to fork its public repository. However, permissions and repository policies may affect the available workflow.

---

# A Practical Data Science Workflow

The previous sections introduced the main GitHub concepts. Now let's connect them in a practical workflow.

Imagine that you are working on a tabular classification project. You want to explore a dataset, prepare the data, train a baseline model, and share your work with other people.

A simple workflow is:

1. Create a project repository.
2. Add a dataset to a Kaggle Notebook.
3. Explore the data and document your decisions.
4. Save a reproducible notebook version.
5. Keep reusable code and project documentation in GitHub.
6. Record meaningful changes with Git commits.
7. Use branches and pull requests when collaborating.

## Creating a Project Repository

Create a new GitHub repository with a descriptive name, such as:

```text
customer-churn-analysis
```

Add a `README.md`, a `.gitignore`, and a license if appropriate.

A basic structure could be:

```text
customer-churn-analysis/
├── notebooks/
│   └── customer_churn_analysis.ipynb
├── src/
├── images/
├── README.md
├── requirements.txt
├── .gitignore
└── LICENSE
```

You can add more folders as the project grows. Do not create unnecessary folders for files that do not exist.

## Connecting a Local Project to GitHub

If you created an empty repository on GitHub, you can clone it to your computer:

```bash
git clone https://github.com/your-username/customer-churn-analysis.git
```

Move into the project directory:

```bash
cd customer-churn-analysis
```

You can now add your notebooks, source code, and documentation.

If you already have a local project, initialize Git in that folder:

```bash
git init
git add .
git commit -m "Initial project structure"
```

Connect it to your GitHub repository:

```bash
git remote add origin https://github.com/your-username/customer-churn-analysis.git
git branch -M main
git push -u origin main
```

Replace the example URL with the URL of your own repository.

## Tracking Changes

As you work on the project, Git can record meaningful stages of development.

For example:

```bash
git status
```

Shows which files have changed.

```bash
git add notebooks/customer_churn_analysis.ipynb
```

Stages the notebook for the next commit.

```bash
git commit -m "Add initial exploratory analysis"
```

Records the staged changes.

```bash
git push
```

Uploads your local commits to GitHub.

Use commit messages that explain what changed. For example:

- `Add data cleaning steps`
- `Create baseline classification model`
- `Update evaluation metrics`
- `Document dataset source`

A commit should represent a meaningful step rather than an unrelated collection of edits.

## Working with Jupyter Notebooks

Jupyter Notebooks are widely used in Data Science because they combine code, text, visualizations, and output in one document.

A notebook usually contains two main types of cells:

- **Code cells:** Run Python or another supported programming language.
- **Markdown cells:** Explain the analysis, document assumptions, and present results.

A well-structured analysis notebook may contain:

1. Project objective
2. Dataset description
3. Imports and configuration
4. Data loading
5. Data inspection
6. Data cleaning
7. Exploratory Data Analysis
8. Feature preparation
9. Model training
10. Model evaluation
11. Conclusion and limitations

For example, a data loading cell might look like this:

```python
from pathlib import Path
import pandas as pd

DATA_PATH = Path("/kaggle/input/your-dataset-folder/your-file.csv")

df = pd.read_csv(DATA_PATH)

print(df.shape)
display(df.head())
```

Replace `your-dataset-folder` and `your-file.csv` with the actual folder and file names shown in your Kaggle Notebook's input panel.

### Good Notebook Practices

- Explain the purpose of each major section.
- Use descriptive variable names.
- Keep cells focused on one task.
- Display important outputs, but avoid unnecessary output.
- Set random seeds when randomness affects your results.
- Record important assumptions and limitations.
- Restart the session and run all cells before publishing a final version.
- Make sure that the notebook does not depend on variables that only exist in an old interactive session.

A notebook should tell a clear story. Readers should understand the question, the method, and the result without having to guess why each cell exists.

## Managing Datasets and Output Files

Data Science projects often use files that are too large or have restrictions on redistribution.

Git is designed to track changes to project files, but it is not always the best place to store large datasets, trained models, or generated artifacts.

Consider the following approach:

- Keep small configuration files and reusable code in Git.
- Document the dataset source and how to obtain it.
- Store large datasets in an appropriate data hosting service.
- Check dataset licenses and competition rules before sharing data.
- Avoid committing private data, credentials, or personal information.
- Document how to reproduce generated outputs.

In Kaggle Notebooks, attached datasets are commonly available under:

```text
/kaggle/input/
```

Files created during a notebook session can be written to:

```text
/kaggle/working/
```

For example:

```python
from pathlib import Path

output_dir = Path("/kaggle/working")
output_dir.mkdir(parents=True, exist_ok=True)

results_path = output_dir / "predictions.csv"
predictions.to_csv(results_path, index=False)

print(f"Saved to: {results_path}")
```

The variable `predictions` should contain the results you want to save. The output folder is useful for generated files, but you should use Kaggle's version and output-saving workflow when you need to preserve and reuse notebook outputs.

> **Important:** Do not assume that files created in a temporary notebook session are permanently stored in your GitHub repository. Save a notebook version and preserve any outputs you need.

---

# Using Kaggle and GitHub Together

Kaggle and GitHub serve related but different purposes.

**Kaggle** provides a platform for accessing datasets, running notebooks, participating in competitions, and sharing Data Science work with the community.

**GitHub** provides repository hosting and version control for code, documentation, and collaborative software development.

Using both platforms can make a Data Science project easier to reproduce, review, and share.

## Creating a Kaggle Notebook

Follow these steps to create a notebook:

1. Sign in to [Kaggle](https://www.kaggle.com/).
2. Open the **Code** or **Notebooks** area.
3. Select **New Notebook**.
4. Choose Python or R, depending on your project.
5. Add a dataset through the notebook's **Add Input** option.
6. Use Markdown cells to explain your analysis and code cells to run it.

You can also start from a dataset page by selecting its notebook or code option.

Kaggle Notebooks support code and Markdown cells. This makes them useful for exploratory data analysis, tutorials, visualizations, and machine learning experiments.

For the official explanation, see [Kaggle Notebooks Documentation](https://www.kaggle.com/docs/notebooks).

## Adding a Dataset to a Notebook

A Kaggle Notebook can use datasets that are available on Kaggle.

1. Open your notebook.
2. Find the **Input** section in the notebook editor.
3. Select **Add Input**.
4. Search for the dataset you need.
5. Add the dataset to your notebook.
6. Inspect the available files and use their displayed paths in your code.

For example:

```python
import os

for dirname, _, filenames in os.walk("/kaggle/input"):
    for filename in filenames:
        print(os.path.join(dirname, filename))
```

This helps you find the exact file path instead of guessing the dataset folder or file name.

Always read the dataset description and license. If you are working with a competition dataset, read and follow the competition rules before using external data or sharing your work.

## Saving a Notebook Version

A notebook that runs successfully in your current interactive session is not necessarily the same as a saved, reproducible version.

When you are ready to create a version:

1. Review the notebook from beginning to end.
2. Check that the input datasets are attached.
3. Make sure that the code does not depend on hidden session state.
4. Use **Save Version**.
5. Choose **Save & Run All** when you want Kaggle to execute the notebook from top to bottom and create a version with its outputs.

A saved version helps other people inspect the code and results associated with that version.

Kaggle also supports quick saving for taking a snapshot without running every cell again. For a tutorial or a final analysis, running the notebook from top to bottom is a useful reproducibility check.

For more information, visit [Kaggle Notebooks Documentation](https://www.kaggle.com/docs/notebooks).

## Linking a Kaggle Notebook to GitHub

You can connect the two platforms through links in your project documentation.

For example, your GitHub README can include:

```markdown
## Related Resources

- Kaggle Notebook: [View the analysis](YOUR_KAGGLE_NOTEBOOK_URL)
- Dataset: [View the dataset](YOUR_KAGGLE_DATASET_URL)
- GitHub Repository: [View the source code](YOUR_GITHUB_REPOSITORY_URL)
```

Replace each placeholder with the actual public URL.

You can also add your GitHub repository link to the Kaggle Notebook's Markdown introduction or conclusion.

This gives readers a clear path between:

- The notebook where the analysis is explained.
- The repository where the project files and history are maintained.
- The dataset page where the source and usage conditions are documented.

## A Suggested Division of Work

| Kaggle | GitHub |
|---|---|
| Explore and analyze Kaggle datasets | Store reusable project code |
| Run notebook experiments | Track code and documentation changes |
| Share notebook versions and results | Review changes through pull requests |
| Participate in competitions | Maintain project structure and history |
| Publish Data Science notebooks | Build a long-term project portfolio |

This division is a suggestion, not a strict rule. You can adapt it to the size and requirements of your project.

> **Tip:** A strong project is more than a model with a high score. Explain the problem, describe the data, document the method, report appropriate metrics, and discuss limitations.

---

# Common Git Commands

The following commands are useful when working with a Data Science project.

| Command | Purpose |
|---|---|
| `git init` | Initialize a Git repository |
| `git clone URL` | Download a remote repository |
| `git status` | Show the current state of the working directory |
| `git add FILE` | Stage a file for the next commit |
| `git add .` | Stage current changes in the directory |
| `git commit -m "message"` | Record staged changes |
| `git log` | Display commit history |
| `git diff` | Show changes that have not been staged |
| `git branch` | List local branches |
| `git switch -c NAME` | Create and switch to a new branch |
| `git switch main` | Switch to the `main` branch |
| `git pull` | Download and integrate remote changes |
| `git push` | Upload local commits |
| `git remote -v` | Display configured remote repositories |

## A Basic Daily Workflow

A common workflow looks like this:

```bash
# Check the current state
git status

# Stage the files you want to save
git add .

# Record the changes
git commit -m "Add exploratory data analysis"

# Upload the commit to GitHub
git push
```

Before starting work on a shared repository, it is often useful to retrieve the latest changes:

```bash
git pull
```

> **Important:** `git add .` stages all eligible changes in the current directory. Review `git status` before committing to make sure that you are not including datasets, secrets, or generated files by mistake.

For a complete reference, visit the [Git documentation](https://git-scm.com/doc).

---

# Exercises

The best way to learn Git and GitHub is to use them. The following exercises help you apply the concepts from this guide.

## Exercise 1: Create Your GitHub Repository

1. Create a public repository named `my-first-data-science-project`.
2. Add a `README.md` file.
3. Add a `.gitignore` file suitable for a Python project.
4. Add a license if you intend to publish reusable code.
5. Write a short description of the project.

**Expected result:** A GitHub repository with a clear title, description, and basic project structure.

## Exercise 2: Create a Kaggle Notebook

1. Choose a public Kaggle dataset.
2. Read its description and license.
3. Create a new Kaggle Notebook.
4. Attach the dataset.
5. List the available input files.
6. Load one file using pandas.
7. Display the first five rows and the shape of the DataFrame.

**Expected result:** A notebook that loads a dataset and explains where the data came from.

## Exercise 3: Write an Exploratory Data Analysis

In your notebook:

1. Describe the dataset.
2. Check column names and data types.
3. Inspect missing values.
4. Calculate basic summary statistics.
5. Create at least two meaningful visualizations.
6. Write a short explanation of what you learned.

**Expected result:** A readable notebook with code, outputs, and explanations.

## Exercise 4: Track Your Project with Git

1. Clone your GitHub repository.
2. Add a notebook or a Python script.
3. Check the changes with `git status`.
4. Commit the changes with a descriptive message.
5. Push the commit to GitHub.
6. Open the repository and inspect the updated files.

**Expected result:** Your project history contains a commit describing the work you added.

## Exercise 5: Improve Your Project Documentation

Update the README file with:

- Project objective.
- Dataset source.
- Tools and libraries.
- Main analysis steps.
- Important findings.
- Kaggle Notebook link.
- Instructions for reproducing the project.

**Expected result:** Another person can understand what the project does and how to explore it.

## Exercise 6: Use a Branch and Pull Request

1. Create a branch named `improve-readme`.
2. Add a section to the README.
3. Commit and push the branch.
4. Open a pull request on GitHub.
5. Review the changes.
6. Merge the pull request if everything is correct.

**Expected result:** You have practiced a basic collaboration workflow.

---

# Common Mistakes

When learning Git, GitHub, and Kaggle, beginners often make a few avoidable mistakes.

### 1. Uploading Every File to GitHub

Large datasets, temporary files, model checkpoints, and generated outputs can make a repository difficult to maintain.

Use `.gitignore` carefully and choose an appropriate place for large files.

### 2. Forgetting the Dataset Source

A notebook that loads `data.csv` without explaining where the file came from is difficult to reproduce.

Document the dataset source, the file names, and any required preparation steps.

### 3. Publishing Secrets

Never upload API keys, passwords, private tokens, or sensitive personal information.

Use environment variables or an appropriate secret-management mechanism instead.

### 4. Relying on Old Notebook State

A notebook may appear to work because variables from earlier cell executions still exist.

Restart the session and run all cells in order before publishing a final version.

### 5. Writing Unclear Commit Messages

Messages such as `update`, `changes`, or `final` do not explain what changed.

Use specific messages such as `Add missing-value analysis` or `Document model evaluation`.

### 6. Reporting Metrics Without Context

A model score alone does not explain whether a model is useful.

Describe the evaluation method, relevant baseline, data split, and limitations. Choose metrics that match the problem.

### 7. Ignoring Dataset and Competition Rules

A dataset being publicly visible does not necessarily mean that it can be redistributed or used without restrictions.

Read the dataset license and the relevant competition rules before sharing data or using external sources.

---

# Conclusion

Git and GitHub are valuable tools for modern Data Science workflows. They help you organize projects, track changes, collaborate with others, and maintain a clear record of your work.

Kaggle provides an environment for exploring datasets, running notebooks, experimenting with models, and sharing results with the community. GitHub complements this workflow by providing repository hosting, version control, and collaboration tools.

To build a strong Data Science portfolio:

- Keep your repositories organized.
- Write clear and helpful README files.
- Document dataset sources and licenses.
- Use `.gitignore` to avoid committing unnecessary files and local secrets.
- Structure notebooks so that other people can follow your analysis.
- Save and test reproducible Kaggle Notebook versions.
- Explain your methods, results, and limitations.
- Use branches and pull requests when collaborating.
- Link your Kaggle notebooks and GitHub repositories.

**The best way to learn Git, GitHub, and Kaggle is to use them together.** Start with a small dataset, create a clear analysis, track your changes, document your decisions, and publish a project that another person can understand and reproduce.

![GitHub and Kaggle Project Portfolio](https://raw.githubusercontent.com/Borna-Etminan/Guides/main/Github%20Guide/assets/8.jpeg)

---

# Useful Resources

- [Kaggle](https://www.kaggle.com/)
- [Kaggle Learn](https://www.kaggle.com/learn)
- [Kaggle Notebooks Documentation](https://www.kaggle.com/docs/notebooks)
- [Kaggle Datasets Documentation](https://www.kaggle.com/docs/datasets)
- [Kaggle Community Guidelines](https://www.kaggle.com/community-guidelines)
- [GitHub](https://github.com/)
- [Git Documentation](https://git-scm.com/doc)
- [GitHub Docs](https://docs.github.com/)
- [GitHub Skills](https://skills.github.com/)
- [GitHub Desktop](https://desktop.github.com/)
- [GitHub Pages](https://pages.github.com/)
- [Choose a License](https://choosealicense.com/)
- [GitHub Flavored Markdown Specification](https://github.github.com/gfm/)
- [Git Ignore Templates](https://github.com/github/gitignore)
