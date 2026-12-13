# Experiment 9: Static Code Analysis and Quality Management Using SonarQube

**Integrating SonarQube with a Maven Project (`GradeCalculator`) and Jenkins CI Pipeline**

---

## Prerequisites & Software Setup

Before starting, ensure the following tools are installed and ready on Windows 10/11:

* **Docker Desktop for Windows:** Running with at least 4 GB RAM allocated.
* **Java Development Kit (JDK):** JDK 25 (`C:\Program Files\Java\jdk-25.0.2`) for running the SonarQube scanner; project targets Java 17.
* **Apache Maven:** Maven 3.10.x (configured in Jenkins and added to Windows `PATH`).
* **Git & GitHub:** Existing repository (`https://github.com/kushal-p16/maven-test.git`).
* **Jenkins:** Running locally as a Windows service at `http://localhost:8080`.
* **Eclipse / VS Code:** With your Maven project (`maven-github-demo1`).

---

## Part A: Start SonarQube Using Docker Desktop

1. Open **Docker Desktop** on Windows and wait until the Docker Engine status shows **Running**.
2. Open Command Prompt (CMD) and start the SonarQube Community Build container:

   ```cmd
   docker run -d --name sonarqube -p 9000:9000 sonarqube:community
   ```

   *(If the container already exists from a previous session, start it using `docker start sonarqube`.)*
3. Verify the container is running:

   ```cmd
   docker ps
   ```
4. Open `http://localhost:9000` in your browser (wait 1–2 minutes for initialization).
5. Sign in with the default administrator credentials:
   * **Username:** `admin`
   * **Password:** `admin`
6. When prompted, set a new password and save it securely.

---

## Part B: Create Project & Generate Analysis Token in SonarQube

1. In SonarQube, go to **Projects** $\rightarrow$ **Create Project** $\rightarrow$ **Create a local project**.
2. Configure the project details and click **Next** $\rightarrow$ **Create project**:
   * **Project display name:** `sonarqube` *(or `Simple Calculator`)*
   * **Project key:** `sonarqube` *(Must match `<sonar.projectKey>` in `pom.xml` exact case)*
   * **Main branch name:** `main`
3. Click the **Administrator** avatar (top right) $\rightarrow$ **My Account** $\rightarrow$ **Security**.
4. Under **Generate Tokens**:
   * **Name:** `calculator-maven-analysis`
   * **Type:** `Project Analysis Token`
   * **Project:** `sonarqube`
5. Click **Generate**, copy the token immediately, and store it securely. *(Never hardcode this token inside `pom.xml`, `Jenkinsfile`, or GitHub.)*

---

## Part C: Configure `pom.xml` & Run Manual Verification

1. Update `pom.xml` in your project root directory so `<sonar.projectKey>` matches your SonarQube project and includes `sonar-maven-plugin`:

   ```xml
   <properties>
       <maven.compiler.release>17</maven.compiler.release>
       <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
       <junit.version>5.10.2</junit.version>
       <maven.compiler.source>17</maven.compiler.source>
       <maven.compiler.target>17</maven.compiler.target>
       <sonar.projectKey>sonarqube</sonar.projectKey>
       <sonar.projectName>sonarqube</sonar.projectName>
       <sonar.host.url>http://localhost:9000</sonar.host.url>
   </properties>
   ```

   And inside `<build><plugins>`:

   ```xml
   <plugin>
       <groupId>org.sonarsource.scanner.maven</groupId>
       <artifactId>sonar-maven-plugin</artifactId>
       <version>5.8.0.7211</version>
   </plugin>
   ```
2. Open Command Prompt inside your project folder (`C:\Users\kusha\Downloads\maven-test-main\maven-test-main`), ensure Maven and JDK 25 are active, set your token, and run the scan:

   ```cmd
   set PATH=%PATH%;C:\Users\kusha\.vscode\extensions\oracle.oracle-java-27.0.1\nbcode\java\maven\bin
   set JAVA_HOME=C:\Program Files\Java\jdk-25.0.2
   set SONAR_TOKEN=YOUR_GENERATED_TOKEN
   mvn clean verify sonar:sonar -Dsonar.token=%SONAR_TOKEN%
   ```
3. Verify `BUILD SUCCESS` and `ANALYSIS SUCCESSFUL` in the terminal, then refresh `http://localhost:9000` to confirm the dashboard displays your project metrics.

---

## Part D: Integrate SonarQube with Jenkins CI Pipeline

1. **Unlock / Log in to Jenkins:** Open `http://localhost:8080`. *(If unlocking for the first time, retrieve the initial password via `type "C:\ProgramData\Jenkins\.jenkins\secrets\initialAdminPassword"` in CMD.)*
2. **Install Plugin:** Go to **Manage Jenkins** $\rightarrow$ **Plugins** $\rightarrow$ **Available plugins**, search for **SonarQube Scanner**, and install it.
3. **Configure SonarQube Server:** Go to **Manage Jenkins** $\rightarrow$ **System** $\rightarrow$ **SonarQube servers** $\rightarrow$ **Add SonarQube**:
   * **Name:** `SonarQube-Local`
   * **Server URL:** `http://localhost:9000`
   * **Server authentication token:** Click **+ Add** $\rightarrow$ **Jenkins** $\rightarrow$ choose **Secret text** $\rightarrow$ paste your SonarQube token $\rightarrow$ set **ID** to `sonarqube-token` $\rightarrow$ click **Add** and select it.
   * Click **Save**.
4. **Verify Tools:** Go to **Manage Jenkins** $\rightarrow$ **Tools** and verify:
   * **JDK Name:** `JDK 25` (`JAVA_HOME`: `C:\Program Files\Java\jdk-25.0.2`)
   * **Maven Name:** `Maven-3.10` (Version `3.10.3`)
5. **Configure `Jenkinsfile`:** Save the following pipeline in the project root:

   ```groovy
   pipeline {
       agent any
       tools {
           jdk 'JDK 25'
           maven 'Maven-3.10'
       }
       stages {
           stage('SCM Synchronization') {
               steps {
                   echo 'Fetching source code from GitHub'
                   checkout scm
               }
           }
           stage('Static Verification') {
               steps {
                   echo 'Validating Maven project'
                   bat 'mvn validate'
               }
           }
           stage('Compilation & Automated Testing') {
               steps {
                   echo 'Compiling and executing JUnit tests'
                   bat 'mvn clean package'
               }
               post {
                   always {
                       junit '**/target/surefire-reports/*.xml'
                   }
               }
           }
           stage('SonarQube Analysis') {
               steps {
                   echo 'Starting SonarQube analysis'
                   withSonarQubeEnv('SonarQube-Local') {
                       bat 'mvn sonar:sonar'
                   }
               }
           }
       }
       post {
           success {
               echo 'Build and SonarQube analysis completed!'
           }
           failure {
               echo 'Pipeline failed. Check Console Output.'
           }
       }
   }
   ```
6. **Initialize Git & Push to GitHub:**

   ```cmd
   git init
   git branch -M main
   git remote add origin https://github.com/kushal-p16/maven-test.git
   git add .
   git commit -m "Add SonarQube configuration and Jenkinsfile"
   git push -u origin main --force
   ```
7. **Create & Run Jenkins Pipeline Job:**
   * Click **+ New Item** $\rightarrow$ enter name (`Calculator-Jenkins`) $\rightarrow$ select **Pipeline** $\rightarrow$ **OK**.
   * Under **Pipeline**, choose **Pipeline script from SCM** $\rightarrow$ **Git** $\rightarrow$ enter `https://github.com/kushal-p16/maven-test.git` $\rightarrow$ set Branch Specifier to `*/main` $\rightarrow$ Script Path `Jenkinsfile` $\rightarrow$ **Save**.
   * Click **Build Now** and verify all stages turn green.

---

## Part E: Demonstrating & Fixing a Code Smell

1. **Introduce Duplicate Condition (`GradeCalculator.java`):** Add the redundant `isPositive` method to trigger a SonarQube reliability/maintainability issue:

   ```java
   public boolean isPositive(int number) {
       if (number > 0) {
           return true;
       } else if (number < 0) {
           return false;
       } else if (number > 0) {
           return true;
       } else {
           return false;
       }
   }
   ```
2. Commit, push to GitHub, and click **Build Now** in Jenkins. Open SonarQube $\rightarrow$ **Issues** to inspect the unreachable duplicate branch finding.
3. **Simplify the Code:** Replace the method with:

   ```java
   public boolean isPositive(int number) {
       return number > 0;
   }
   ```
4. Commit, push, and trigger Jenkins again. Refresh SonarQube to verify **0 New Issues** and **Quality Gate: Passed**.

---

## Troubleshooting Log (Issues Faced & Resolutions)

| Issue Encountered | Root Cause | Solution Applied |
| :--- | :--- | :--- |
| **`'mvn' is not recognized as an internal or external command`** | Standalone Apache Maven `bin` folder was not added to the Windows `PATH` variable. | Located Maven via `where /r C:\ mvn.cmd` and added `C:\Users\kusha\.vscode\extensions\oracle.oracle-java-27.0.1\nbcode\java\maven\bin` to `PATH` (and configured `Maven-3.10` in Jenkins Tools). |
| **SonarQube dashboard showed *"Project's Main Branch is not analyzed yet"*** | Case-sensitive mismatch between the project key created in SonarQube (`sonarqube`) and `<sonar.projectKey>` in `pom.xml` (`Simple-Calculator`). | Updated `<sonar.projectKey>` and `<sonar.projectName>` in `pom.xml` to `sonarqube` to match the SonarQube dashboard project key. |
| **`The scanner bootstrapping has failed!`** | Scanner was invoked under bleeding-edge JDK 27 or with an unset/cached session token. | Set `JAVA_HOME` explicitly to `C:\Program Files\Java\jdk-25.0.2`, verified `SONAR_TOKEN` in the active terminal session, and cleared stale cache if needed. |
| **Unable to find `C:\ProgramData` in File Explorer** | `ProgramData` is a hidden Windows system folder by default. | Retrieved the Jenkins unlock key directly from CMD using `type "C:\ProgramData\Jenkins\.jenkins\secrets\initialAdminPassword"`. |
| **`fatal: not a git repository (or any of the parent directories): .git`** | The project folder (`maven-test-main`) was downloaded as a ZIP archive without Git metadata. | Initialized Git locally with `git init`, renamed branch via `git branch -M main`, linked `origin`, and pushed using `git push -u origin main --force`. |
