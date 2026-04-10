# Documentation
- 1) Quality Assurance and Test Coverage Documentation
- 2) End User Documentation

---

# 1) Quality Assurance and Test Coverage Documentation

This document outlines the mechanisms, tools, and practices implemented to ensure software quality, security, and maintain test coverage across this project.

## 1. Quality Analysis and Security Tools

### 1.1 Static Code Analysis

*   **SonarCloud**: We use SonarCloud for continuous inspection of code quality. It performs static code analysis to detect bugs, code smells, and security vulnerabilities in the Java codebase.
*   **GitHub CodeQL**: Integrated into our CI/CD pipeline (`.github/workflows/codeql.yml`), CodeQL is a semantic code analysis engine that runs on a schedule and on pull requests to discover critical vulnerabilities across the codebase, ensuring high security standards are maintained.
*   **PMD Analysis**: We utilize PMD (`.github/workflows/pmd_analysis.yml`) to scan our Java code for common flaws and error-prone patterns. The build is configured to automatically fail if there are 50 or more violations, enforcing a strict baseline for code cleanliness. PMD results are exported as SARIF files and uploaded to GitHub's code scanning dashboard.

### 1.2 Dependency Management & Supply Chain Security

*   **Dependabot**: We use GitHub Dependabot (`.github/dependabot.yml`) configured to run weekly. It automatically creates pull requests to keep our Maven dependencies and GitHub Actions up to date, limiting open PRs to 10 per ecosystem to keep updates manageable.
*   **Dependency Review Action**: Configured in `.github/workflows/dependency-review.yml`, this action intercepts pull requests and scans dependency manifest changes. It blocks PRs that introduce known-vulnerable package versions into our repository.
*   **OSSF Scorecard**: We integrate the OpenSSF Scorecard (`.github/workflows/scorecard.yml`) to continuously assess our supply-chain security practices. Running weekly or on pushes to our core branches, it audits outbound calls and checks repository hygiene, exporting the results to GitHub's built-in code scanning dashboard.

## 2. Test Coverage and Frameworks

### 2.1 Testing Frameworks

The backend is extensively tested using a combination of unit testing and Behavior-Driven Development (BDD) frameworks:

*   **JUnit 5 (Jupiter)**: Used as the primary framework for writing and executing unit tests in the Java backend. 
*   **Cucumber**: Utilized for Behavior-Driven Development (BDD). It allows us to write acceptance tests in plain text (Gherkin syntax), making the test scenarios readable and understandable by all stakeholders.

### 2.2 Test Coverage Measurement

To guarantee and maintain test coverage, we employ the following tools:

*   **JaCoCo (Java Code Coverage)**: Our Maven build configuration integrates the `jacoco-maven-plugin`. JaCoCo generates detailed test coverage reports (`target/site/jacoco`), allowing us to monitor which parts of our codebase are covered by tests and identify areas that need more testing.
*   **Maven Cucumber Reporting**: We use the `maven-cucumber-reporting` plugin to generate rich, visual HTML reports from the Cucumber JSON execution results. These reports provide a clear overview of feature and scenario pass/fail rates.

---

## 3. Continuous Integration and Deployment

Our project leverages GitHub Actions to automate the execution of tests and quality checks on every push and pull request. This ensures that no code is merged without passing all quality gates.

*   **Automated Deployment**: We have set up an automated deployment workflow (`.github/workflows/Deployment.yml`) that triggers on any push to the `master` branch.
*   **Deployment Mechanism**: A Dockerfile is configured in the front and backend section of the project. The docker Compose file at the source of the project bootstraps the API first and only start the GUI when the API is up. The proxy docker network is to be shared with the reverse proxy to enable both the API and GUI to communicate through the reverse-proxy. Doing so permits to have SSL configured even if the backend only accepts http requests.
*   **Deployment from the workflow**: It uses a simple scheme by : first, connecting to the designated host (stored in GitHub secrets). Then pulling the latest changes from the master branch and finally by reconstructing and restarting the containerized application using `docker compose up -d --build`.

---

## 4. Frontend Quality

Currently, the Vue.js frontend primarily relies on manual testing.


---
---
# 2) End User Documentation
## Technical Setup & Execution

### Prerequisites
- **Java 25** (backward compatible, but 25 is recommended)
- **Maven** (for compiling and managing Java dependencies)
- **Node.js and npm** (for the Vue.js frontend)
- **Docker & Docker Compose** (for production server containerization)

### Compilation and Testing
To compile the project and install all required dependencies (including JUnit and Cucumber):
```bash
cd backend
mvn clean install
```
To execute the test suite (Unit tests & BDD scenarios) and generate the JaCoCo code coverage report:
```bash
cd backend
mvn test
```
---

## Command Line Interface (CLI)

For users who prefer the terminal, the application provides an interactive CLI module.

### Starting the CLI
Make sure you are in the `backend` directory and run:
```bash
mvn exec:java
```

### CLI Usage & Commands
Once the CLI is running, you will see a `calc>` prompt. You can evaluate mathematical expressions directly.

**General Commands:**
*   `calc> <expression>` : Evaluates the mathematical expression.
*   `calc> eval <expression>` : Explicitly evaluates the expression (same as above).
*   `calc> precision <number>` : Sets the floating-point precision to `<number>` digits after the comma.
*   `calc> mode <mode>` : Sets the angle mode to RAD or DEG.
*   `calc> help` : Displays the interactive help message.
*   `calc> exit` : Exits the calculator session safely.

**Available Operators:**
*   `+` (Addition), `-` (Subtraction), `*` (Multiplication), `//` (Division), `**` (Power)

**Available Functions:**
*   **Trigonometric**: `sin(x)`, `cos(x)`, `tan(x)`
*   **Inverse trigonometric**: `asin(x)`, `acos(x)`, `atan(x)`
*   **Hyperbolic**: `sinh(x)`, `cosh(x)`, `tanh(x)`
*   **Logarithms**: `ln(x)`, `log(x)`
*   **Square root**: `sqrt(x)`
*   **Random Generators**: 
    *   `randint(max)` or `randint(seed, max)`: Random integer in [0, max]
    *   `randrat(max)` or `randrat(seed, max)`: Random rational a/b
    *   `randreal()` or `randreal(seed)`: Random real in [0, 1]
    *   `randcomplex()` or `randcomplex(seed)`: Random complex a + ib

**Constants & Numbers:**
*   `pi` (Archimedes' constant 3.1415...)
*   `e` (Euler's number 2.7182...)
*   `i` (Imaginary unit)
*   Standard integers and decimals are supported natively (e.g. 42, 3.14).

---

## Frontend web interface doc

The frontend is a Graphical User Interface (GUI) built with **Vue.js 3** that allows users to interact with the calculator without using CLI commands or raw API requests.

###  Getting Started
* **Environment Detection:** The UI is "environment-aware." It automatically switches between `http://localhost:1523/api` (Development) and secure `/api` (Production) based on the build context.
* **Dependencies:** Managed via **npm**, using **Axios** for asynchronous communication and **Vite** for optimized performance.
* **Run the backend**: since the folder `backend` run `mvn spring-boot:run`.

### User Instructions
1.  **Standard operations:** Use the numeric keypad and basic operators (+, -, x, /).
2.  **Scientific functions:** * Buttons like `sin`, `cos`, `log` append functions to the display. 
    * **Note:** Logarithms require two parameters: `log(value, base)`.
    * Use `pi`, `e`, and `i` for complex or trigonometric calculations.
3.  **Scientific notation:** Use the `E` button to input large numbers (e.g., `5E10`).

###  Other features
* **Precision Control:** Users can adjust the decimal precision via the **+ / -** buttons. This setting is sent in the request payload to the evaluator service to ensure the desired accuracy.
* **Angle Modes:** Toggle between **RAD** (Radians) and **DEG** (Degrees) using the radio buttons. This sends a POST request to the server to update the calculation context.
* **Random number gennerator:**
    1.  Click the **rnd** button to open the configuration modal.
    2.  Select the **Atom Type** (Integer, Real, Rational, Complex).
    3.  Set a **Max** value (> 0) and an optional **Seed** for reproducibility.
    4.  Click "Generate" to insert the result directly into the current expression.

###  Error Handling
* **Visual Feedback:** If an expression is mathematically invalid (e.g., division by zero) or if the backend server is unreachable, the display will show `Error`.
* **Request Validation:** The UI prevents empty or invalid random generation requests (e.g., negative max values) before they reach the API.

---

## REST API doc

The REST API is implemented using **Spring Boot**, a Java-based framework that relies on a routing and service architecture.

### Launch the server
* The API server can be started using the command `mvn spring-boot:run`. After launching the server, the API will be accessible at `localhost:1523`.

### Provided services
The following list presents the services currently provided by the API and the requests required to access them.
* **Ping**: Available at the `/api/ping` endpoint. This endpoint simply returns the value `pong`. It can be used to verify that the server is running.
* **Expression evaluation** : Accessible via the route `/api/evaluate`. This endpoint requires a **POST** request with a body containing the parameters   `expression` and `precision`. The response contains the evaluation result and a success code. The success code is 1 if the evaluation succeeded and 0 otherwise. If the evaluation fails, the result field will be empty. 
* **Random number generator** : Accessible via the route `/api/random`. This endpoint uses a `GET` request and requires the parameters `type` and `max`, which represent the type of number to generate and the maximum value it can reach. The type field accepts the following values: `INTEGER`, `RATIONAL`, `REAL`, and `COMPLEX`. Real numbers are always generated in the range `[0, 1]`. For complex numbers, both the real and imaginary parts are generated within the same range. An optional `seed` parameter can also be provided to initialize the random number generator. The response contains the generated number and the same success code described above. (example request : `localhost:1523/api/random?type=INTEGER&max=100&seed=64952`
* **Angle representation mode**: Available at the `/api/setAngleMode` endpoint. This endpoint requires a **POST** request with a body containing the `angleMode` parameter. The accepted values are `DEG` and `RAD`. The API validates the value and updates the calculator context accordingly.