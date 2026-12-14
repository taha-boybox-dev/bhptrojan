# ◈ BHP Trojan

<p align="center">
  <b>GitHub-Based Remote Configuration & Modular Control — Python Research Project</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.12+-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Platform-Cross--Platform-111827?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Architecture-Modular-7c3aed?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Version-0.1.0-orange?style=for-the-badge" />
</p>

<p align="center">
  <i>Exploring modular Python architecture and GitHub API integration.</i>
</p>

---

## ◈ Overview

**BHP Trojan** is a Python-based research project inspired by the GitHub-based remote configuration architecture discussed in *Black Hat Python*.

The project explores how a centralized GitHub repository can serve as a configuration source for multiple modular components.

Its architecture separates configuration management, module organization, and data storage into independent components.

The current implementation uses simulated module execution and does not implement remote code execution or actual remote data uploads.

## ⚡ Key Components

| Component             | Description                                      |
| --------------------- | ------------------------------------------------ |
| GitHub Integration    | Repository communication using `github3.py`      |
| Configuration Manager | Reads and processes JSON configuration           |
| Modular Architecture  | Separates functionality into independent modules |
| Data Structure        | Organizes simulated execution results            |
| GitImporter           | Demonstrates Python import-hook architecture     |
| Threading             | Demonstrates concurrent module processing        |

## 🏗️ Architecture

```text
              GitHub Repository
                      |
                      |
              Configuration
                      |
                      v
              +---------------+
              |  Trojan Class |
              +---------------+
                      |
             Configuration Parser
                      |
                      v
              +---------------+
              | Module Manager|
              +---------------+
                      |
             +--------+--------+
             |        |        |
             v        v        v
          Module  Module   Module
             |        |        |
             +--------+--------+
                      |
                      v
              Simulated Results
```

## 📁 Project Structure

```text
bhptrojan/
│
├── config/
│   └── abc.json
│
├── data/
│
├── modules/
│
├── environment.py
├── git_trojan.py
│
├── pyproject.toml
├── uv.lock
└── .gitignore
```

### File Descriptions

**`git_trojan.py`**

Main project module containing:

* `github_connect()` — GitHub API connection.
* `get_file_contents()` — Repository file retrieval.
* `Trojan` — Configuration management and simulated module processing.
* `GitImporter` — Python import-hook demonstration.

**`environment.py`**

A sample module demonstrating environment-variable inspection.

**`config/abc.json`**

Example JSON configuration describing module entries.

**`modules/`**

Directory reserved for modular components.

**`data/`**

Directory reserved for organizing project data.

## 🧰 Technology Stack

* Python 3.12+
* GitHub REST API integration
* `github3.py`
* JSON
* Python Threading
* Python Import System

## 📦 Requirements

* Python 3.12 or newer
* Git
* GitHub account for repository integration experiments

Dependency:

```bash
pip install github3.py
```

## 🔬 Technical Concepts

This project explores several Python and cybersecurity concepts:

**1. GitHub API Integration**

Understanding how Python applications interact with repositories through API authentication and repository operations.

**2. Modular Programming**

Separating functionality into independent components to improve maintainability.

**3. Configuration-Driven Architecture**

Using JSON configuration to describe module entries and organize application behavior.

**4. Python Import Hooks**

Exploring `sys.meta_path`, `find_spec()`, `create_module()` and `exec_module()`.

**5. Concurrent Execution**

Using Python threads to demonstrate independent module-processing tasks.

## 🔐 Security Considerations

* Never commit GitHub Personal Access Tokens.
* Store credentials outside the repository.
* Use minimum required API permissions.
* Rotate any token that has been accidentally exposed.
* Use isolated environments for security research.
* Do not use the project against systems without authorization.

This repository is intended for educational research and controlled laboratory experimentation.

## 🚧 Current Status

**Version:** 0.1.0

The current source code contains simulated implementations for selected operations.

| Feature                      | Status          |
| ---------------------------- | --------------- |
| GitHub API integration       | Implemented     |
| JSON configuration parsing   | Implemented     |
| Module organization          | Implemented     |
| Simulated module execution   | Implemented     |
| Import-hook demonstration    | Implemented     |
| Actual remote code execution | Not implemented |
| Actual remote data upload    | Not implemented |

## 👨‍💻 Author

**Taha**

GitHub: [@taha-boybox-dev](https://github.com/taha-boybox-dev)

Repository: [bhptrojan](https://github.com/taha-boybox-dev/bhptrojan)

---

<p align="center">
  <b>BLACK HAT PYTHON RESEARCH</b>
  <br/>
  <sub>Learn. Analyze. Understand.</sub>
</p>
