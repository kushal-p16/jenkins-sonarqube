# Static Code Analysis & CI Quality Management with SonarQube and Jenkins

This repository demonstrates **Experiment 9 (DevOps Laboratory)**: integrating **SonarQube Community Build** static code analysis into an automated **Maven** and **Jenkins Declarative Pipeline** workflow on Windows.

## Overview

Building and passing unit tests alone does not guarantee maintainable, bug-free, or secure code. This project extends a Java Maven application (`GradeCalculator`) with automated static code inspection:

1. **Source Control:** Code changes are pushed to GitHub (`main` branch).
2. **Build & Test Automation:** Jenkins checks out the repository, validates the POM, compiles the Java 17 source code, and executes JUnit 5 tests.
3. **Static Code Analysis:** The `sonar-maven-plugin` scans the codebase and publishes metrics (Bugs, Vulnerabilities, Code Smells, Duplications, and Quality Gate status) to a local SonarQube server running in Docker Desktop.

## Project Structure

```text
maven-test/
├── pom.xml                                                 # Maven configuration with JUnit 5 & SonarQube scanner plugin
├── Jenkinsfile                                             # Declarative CI pipeline with SonarQube Analysis stage
└── src/
    ├── main/java/com/example/maven_github_demo1/
    │   └── GradeCalculator.java                            # Application source code
    └── test/java/com/example/maven_github_demo1/
        └── GradeCalculatorTest.java                        # JUnit 5 unit tests
```

## Tech Stack

* **Language & Build:** Java 17 (Runtime: JDK 25), Apache Maven 3.10
* **Testing Framework:** JUnit Jupiter 5.10.2
* **Static Analysis Server:** SonarQube Community Build (Docker container on port `9000`)
* **CI Server:** Jenkins (Windows Service on port `8080`) with *SonarQube Scanner* plugin

## Quick Start

### 1. Start SonarQube Server

```bash
docker run -d --name sonarqube -p 9000:9000 sonarqube:community
```

Access the dashboard at `http://localhost:9000` (default credentials: `admin` / `admin`).

### 2. Run Local Maven Build & SonarQube Scan

Set your generated SonarQube Project Analysis Token as an environment variable and execute Maven:

**Windows Command Prompt:**

```cmd
set SONAR_TOKEN=your_sonarqube_token_here
mvn clean verify sonar:sonar -Dsonar.token=%SONAR_TOKEN%
```

**PowerShell:**

```powershell
$env:SONAR_TOKEN="your_sonarqube_token_here"
mvn clean verify sonar:sonar "-Dsonar.token=$env:SONAR_TOKEN"
```

### 3. Jenkins Pipeline Execution

The `Jenkinsfile` automates four stages:

1. **SCM Synchronization** – Checks out code from GitHub.
2. **Static Verification** – Runs `mvn validate`.
3. **Compilation & Automated Testing** – Runs `mvn clean package` and archives JUnit reports.
4. **SonarQube Analysis** – Executes `mvn sonar:sonar` inside `withSonarQubeEnv('SonarQube-Local')` using Jenkins Secret Text credentials (`sonarqube-token`).
