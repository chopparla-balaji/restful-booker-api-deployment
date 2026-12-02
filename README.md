
# Restful Booker API Deployment

![Jenkins](https://img.shields.io/badge/Jenkins-CI%2FCD-blue)
![Pipeline](https://img.shields.io/badge/Pipeline-Automation-green)
![Windows Agent](https://img.shields.io/badge/Windows-Agent-0078D4)
![Python](https://img.shields.io/badge/Python-3.11+-blue)
![Pytest](https://img.shields.io/badge/Pytest-8-orange)

## Project Overview

This repository contains the Jenkins pipeline configuration for the Restful Booker API Automation Framework.

It automates API test execution using Pytest on a Windows agent.

---

## Pipeline Stages

1. **Connect GitHub Repository** – Clones the Restful Booker API Automation Framework from GitHub into the `restful/` directory.
2. **Install Packages** – Installs all required Python dependencies from `requirements.txt`.
3. **Execute Restful Automation Test Scripts** – Runs all Pytest API test cases against the Restful Booker API.

---

## Prerequisites

- Jenkins with a Windows agent.
- Python and pip installed on the agent.

---

## Pipeline Parameters

| Parameter | Default | Description |
|---|---|---|
| `BASE_URL` | `https://restful-booker.herokuapp.com` | API base URL |
| `TEST_USERNAME` | `admin` | API authentication username |
| `PASSWORD` | `password123` | API authentication password |

---

## Usage

1. Create a Jenkins Pipeline job.
2. Configure the GitHub repository URL: `https://github.com/chopparla-balaji/restful-booker-api-deployment`
3. Select the `main` branch.
4. Set the script path to `Jenkinsfile`.
5. Run the Jenkins pipeline.

---

## Test Execution Command

```bash
pytest -v -s tests/
```

---

## Framework Repository

The automation framework is maintained separately:

**[restful-booker-api-automation](https://github.com/chopparla-balaji/restful-booker-api-automation)**

---

## Tools & Technologies

- Jenkins
- Python
- Pytest
- Requests
- Git & GitHub

---

**Purpose:** Automating Restful Booker API test execution through Jenkins CI/CD.
