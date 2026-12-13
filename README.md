# Hybrid CI/CD Pipeline Automation with AWS EC2 Self-Hosted Runners

An event-driven Continuous Integration pipeline built with **GitHub Actions** that dynamically routes jobs between **GitHub-hosted runners** and **hardened AWS EC2 Ubuntu self-hosted runners** using custom runner labels.

## Architecture & Workflow Overview

1. **Trigger:** Fires automatically on `push` and `pull_request` events targeting the main branch.
2. **Dynamic Runner Routing:** Uses custom labels (`runs-on: [self-hosted, linux, x64, aws-ec2]`) to execute compute-heavy or network-restricted jobs on dedicated AWS EC2 instances while keeping lightweight checks on GitHub-hosted runners.
3. **Isolated Runtime & Caching:** Provisions isolated Python environments (`actions/setup-python`) with pip dependency caching to reduce build execution time.
4. **Automated Quality Gates:** Executes `pytest` suites on every commit, blocking downstream stages if any unit or integration check fails.

## Key Engineering Highlights

* **Zero Broken Builds:** Enforced mandatory status checks and automated `pytest` validation prior to merge.
* **Runner Lifecycle Management:** Configured the GitHub Actions runner agent as a `systemd` background service (`svc.sh`) on Ubuntu EC2 for automatic recovery across instance reboots.
* **Least-Privilege Security:** Scoped EC2 Security Groups to outbound HTTPS (`443`) polling only—eliminating the need to expose inbound SSH or webhook ports to the public internet.

## Tech Stack

* **CI/CD:** GitHub Actions (YAML Workflows, Custom Labels, Matrix/Job Routing)
* **Cloud & OS:** AWS EC2 (Ubuntu Linux, `systemd`)
* **Testing & Runtime:** Python, `pytest`, `pip` caching

## Setup & Execution Flow

1. Provision an Ubuntu EC2 instance and attach an IAM role with scoped permissions.
2. Register the instance under **Repository Settings > Actions > Runners** and install the runner as a `systemd` service.
3. Push a commit to trigger `.github/workflows/` and verify job routing and `pytest` gate execution in the **Actions** tab.
