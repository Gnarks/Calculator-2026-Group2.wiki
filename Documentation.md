Group members must use the Wiki tab to provide detailed information about the mechanisms that have been used and put in place for ensuring and keeping track of the quality (e.g., which static and dynamic quality analysis tools have been used), test coverage (which testing frameworks were used and how was test coverage guaranteed and maintained), AI usage (see point 9 above). This documentation must be kept up-to-date throughout the project.

+

End-user documentation. The project should come with user instructions as to how to use specific implemented functionalities, especially if these functionalities may not be intuitive in use, or may necessitate specific instructions to be used properly. Each group can decide how to provide these instructions (e.g. textually in the Wiki, or through a video presenting a live demo of how to use all functionalities that are part of the final release).

---

## Frontend web interface doc

The frontend is a Graphical User Interface (GUI) built with **Vue.js 3** that allows users to interact with the calculator without using CLI commands or raw API requests.

###  Getting Started
* **Environment Detection:** The UI is "environment-aware." It automatically switches between `http://localhost:1523/api` (Development) and secure `/api` (Production) based on the build context.
* **Dependencies:** Managed via **npm**, using **Axios** for asynchronous communication and **Vite** for optimized performance.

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

