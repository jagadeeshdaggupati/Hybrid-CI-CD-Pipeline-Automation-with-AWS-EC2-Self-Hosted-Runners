# GitHub Actions CI/CD with GitHub-Hosted and Self-Hosted Runners

## 📌 Project Overview

This project demonstrates a CI workflow using **GitHub Actions** with both **GitHub-hosted runners** and an **AWS EC2 self-hosted runner**.

The objective is to understand how GitHub Actions executes CI jobs in different runner environments and how a self-hosted runner can be connected to GitHub and used to execute automated tests.

---

## 🏗️ Architecture

```text
                         GitHub Repository
                                │
                                ▼
                         GitHub Actions
                          /           \
                         /             \
                        ▼               ▼
               GitHub-Hosted      Self-Hosted
                   Runner             Runner
                                      │
                                      ▼
                                  AWS EC2
                                   Ubuntu
                                      │
                                      ▼
                               Python + Pytest
                       

Both workflows:
        │
        ▼
   Checkout Code
        │
        ▼
   Setup Python
        │
        ▼
 Install Dependencies
        │
        ▼
    Run Pytest
        │
        ▼
     ✅ Tests Passed
```

---

## 🚀 What I Implemented

### 1. GitHub-Hosted Runner

Created a GitHub Actions workflow using:

```yaml
runs-on: ubuntu-latest
```

The workflow automatically:

1. Checks out the repository.
2. Sets up Python 3.12.
3. Installs pytest.
4. Executes the automated tests.

GitHub provides and manages the runner environment.

---

### 2. Self-Hosted Runner

Configured an **AWS EC2 Ubuntu instance** as a GitHub Actions self-hosted runner.

The workflow uses:

```yaml
runs-on: [self-hosted, linux, x64]
```

The job is therefore routed to the configured self-hosted Linux x64 runner.

The EC2 runner executes the same CI process:

1. Checks out the repository.
2. Sets up Python.
3. Installs pytest.
4. Executes the automated tests.

---

## 🧪 Application

The project contains a simple Python addition function with an automated pytest test.

### Application

```python
def add(a, b):
    return a + b
```

### Test

```python
def test_add():
    assert add(2, 3) == 5
```

The test is executed automatically through both GitHub Actions workflows.

---

## 📂 Project Structure

```text
github-actions-ci-cd-runners/
│
├── .github/
│   └── workflows/
│       ├── github-hosted.yml
│       └── self-hosted.yml
│
├── src/
│   ├── addition.py
│   └── test_addition.py
│
├── .gitignore
└── README.md
```

---

## ⚙️ GitHub Actions Workflow

### GitHub-Hosted Runner

Created a GitHub Actions workflow using:

`runs-on: ubuntu-latest`

![GitHub Hosted Runner Success](screenshots/github-hosted-success.png)



### Self-Hosted Runner

Configured an AWS EC2 Ubuntu instance as a GitHub Actions self-hosted runner.

![Self Hosted Runner Online](screenshots/self-hosted-runner-online.png)

![Self Hosted Runner Success](screenshots/self-hosted-success.png)

```yaml
runs-on: [self-hosted, linux, x64]
```

Both workflows use GitHub Actions to automate the testing process.

---

## 🛠️ Technologies Used

* Git
* GitHub
* GitHub Actions
* YAML
* Python
* Pytest
* Linux
* Ubuntu
* AWS EC2
* Self-Hosted GitHub Actions Runner
* CI/CD

---

## 📊 GitHub-Hosted vs Self-Hosted Runners

| Feature          | GitHub-Hosted          | Self-Hosted                            |
| ---------------- | ---------------------- | -------------------------------------- |
| Infrastructure   | Managed by GitHub      | Managed by me                          |
| Machine          | GitHub-provided runner | AWS EC2                                |
| Environment      | GitHub-managed         | User-managed                           |
| Customization    | Limited                | High                                   |
| Maintenance      | GitHub                 | User                                   |
| Runner Selection | `ubuntu-latest`        | `self-hosted, linux, x64`              |
| Use Case         | Standard CI workloads  | Custom environments and infrastructure |

---

## 🎯 Key Learnings

Through this project, I gained hands-on experience with:

* Creating GitHub Actions workflows using YAML.
* Triggering workflows using Git pushes.
* Using GitHub-hosted runners.
* Configuring and connecting a self-hosted runner.
* Running GitHub Actions jobs on an AWS EC2 instance.
* Using runner labels to target a specific self-hosted environment.
* Automating Python testing using pytest.
* Troubleshooting GitHub Actions workflow and dependency issues.
* Understanding the difference between managed and self-managed CI infrastructure.

---

## ✅ Project Outcome

Successfully implemented and tested CI workflows using:

**GitHub-hosted runner → ✅**

**AWS EC2 self-hosted runner → ✅**

Both workflows successfully execute the Python test suite through GitHub Actions.

---

## 🔗 Repository

GitHub Repository:

`https://github.com/jagadeeshdaggupati/github-actions-ci-cd-runners`

---

## 👨‍💻 Author

**Daggupati Jagadeesh**

Aspiring DevOps Engineer | AWS | Docker | Kubernetes | Jenkins | Terraform | GitHub Actions | Linux

