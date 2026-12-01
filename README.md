# Simple-Calculator-built-with-React-Project
# Ex04 Simple Calculator - React Project
## Date:01-12-2026
## Name : JESSIE J
## Reg No :212225040153

## AIM
To  develop a Simple Calculator using React.js with clean and responsive design, ensuring a smooth user experience across different screen sizes.

## ALGORITHM
### STEP 1
Create a React App.

### STEP 2
Open a terminal and run:
  <ul><li>npx create-react-app simple-calculator</li>
  <li>cd simple-calculator</li>
  <li>npm start</li></ul>

### STEP 3
Inside the src/ folder, create a new file Calculator.js and define the basic structure.

### STEP 4
Plan the UI: Display screen, number buttons (0-9), operators (+, -, *, /), clear (C), and equal (=).

### STEP 5
Create a new file Calculator.css in src/ and add the styling.

### STEP 6
Open src/App.js and modify it.

### STEP 7
Start the development server.
  npm start

### STEP 8
Open http://localhost:3000/ in the browser.

### STEP 9
Test the calculator by entering numbers and operations.

### STEP 10
Fix styling issues and refine content placement.

### STEP 11
Deploy the website.

### STEP 12
Upload to GitHub Pages for free hosting.

## PROGRAM

App.jsx:
```

import { useState } from "react";
import "./App.css";

function App() {
  const [display, setDisplay] = useState("0");
  const [firstNumber, setFirstNumber] = useState(null);
  const [operator, setOperator] = useState(null);
  const [waiting, setWaiting] = useState(false);

  // Number button
  function handleNumber(value) {
    if (display === "Error" || waiting) {
      setDisplay(value);
      setWaiting(false);
    } else {
      setDisplay(display === "0" ? value : display + value);
    }
  }

  // Decimal button
  function handleDecimal() {
    if (display === "Error" || waiting) {
      setDisplay("0.");
      setWaiting(false);
    } else if (!display.includes(".")) {
      setDisplay(display + ".");
    }
  }

  // Operator buttons
  function handleOperator(op) {
    if (display === "Error") return;

    setFirstNumber(Number(display));
    setOperator(op);
    setWaiting(true);
  }

  // Equal button
  function handleEqual() {
    if (operator === null || firstNumber === null) return;

    const secondNumber = Number(display);
    let result;

    switch (operator) {
      case "+":
        result = firstNumber + secondNumber;
        break;

      case "-":
        result = firstNumber - secondNumber;
        break;

      case "*":
        result = firstNumber * secondNumber;
        break;

      case "/":
        result = secondNumber === 0
          ? "Error"
          : firstNumber / secondNumber;
        break;

      default:
        return;
    }

    setDisplay(
      result === "Error"
        ? "Error"
        : String(Number(result.toFixed(8)))
    );

    setFirstNumber(null);
    setOperator(null);
    setWaiting(true);
  }

  // Clear button
  function handleClear() {
    setDisplay("0");
    setFirstNumber(null);
    setOperator(null);
    setWaiting(false);
  }

  // Delete button
  function handleDelete() {
    if (waiting || display === "Error") {
      setDisplay("0");
      setWaiting(false);
    } else {
      setDisplay(
        display.length > 1
          ? display.slice(0, -1)
          : "0"
      );
    }
  }

  // Percentage button
  function handlePercent() {
    if (display !== "Error") {
      setDisplay(String(Number(display) / 100));
      setWaiting(false);
    }
  }

  return (
    <div className="app">

      {/* Heading */}
      <header className="page-header">

        <p className="tagline">
          EVERYDAY MATHEMATICS
        </p>

        <h1>
          Simple <span>Calculator.</span>
        </h1>

        <p className="subtitle">
          A clean space for quick calculations.
        </p>

      </header>

      {/* Calculator */}
      <div className="calculator">

        <div className="calculator-top">
          <span>STANDARD</span>
          <span className="ready">● READY</span>
        </div>

        {/* Display */}
        <div className="display">
          {display}
        </div>

        {/* Calculator Buttons */}
        <div className="buttons">

          <button className="special" onClick={handleClear}>
            AC
          </button>

          <button className="special" onClick={handleDelete}>
            ⌫
          </button>

          <button className="special" onClick={handlePercent}>
            %
          </button>

          <button className="operator" onClick={() => handleOperator("/")}>
            ÷
          </button>

          <button onClick={() => handleNumber("7")}>7</button>
          <button onClick={() => handleNumber("8")}>8</button>
          <button onClick={() => handleNumber("9")}>9</button>

          <button className="operator" onClick={() => handleOperator("*")}>
            ×
          </button>

          <button onClick={() => handleNumber("4")}>4</button>
          <button onClick={() => handleNumber("5")}>5</button>
          <button onClick={() => handleNumber("6")}>6</button>

          <button className="operator" onClick={() => handleOperator("-")}>
            −
          </button>

          <button onClick={() => handleNumber("1")}>1</button>
          <button onClick={() => handleNumber("2")}>2</button>
          <button onClick={() => handleNumber("3")}>3</button>

          <button className="operator" onClick={() => handleOperator("+")}>
            +
          </button>

          <button onClick={() => handleNumber("00")}>00</button>
          <button onClick={() => handleNumber("0")}>0</button>
          <button onClick={handleDecimal}>.</button>

          <button className="equal" onClick={handleEqual}>
            =
          </button>

        </div>

        <p className="tip">
          Tip: Use AC to reset your calculation
        </p>

      </div>

      {/* Footer */}
      <footer className="footer">

        <div className="footer-line"></div>

        <p>
          Designed & developed with <span>React.js</span>
        </p>

        <p>
          Simple • Smart • Responsive
        </p>

      </footer>

    </div>
  );
}

export default App;

```

App.css:
```

@import url('https://fonts.googleapis.com/css2?family=Poppins:wght@400;500;600;700;800&display=swap');

/* General settings */

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

html,
body,
#root {
  min-height: 100%;
  width: 100%;
}

body {
  font-family: 'Poppins', sans-serif;
}

/* Main background */

.app {
  min-height: 100vh;
  width: 100%;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 35px 20px;
  background: #FFFFFF;
  color: #4A172C;
}

/* Heading section */

.page-header {
  text-align: center;
  margin-bottom: 26px;
}

.tagline {
  font-size: 10px;
  font-weight: 700;
  letter-spacing: 3px;
  color: #8A465C;
  margin-bottom: 10px;
}

.page-header h1 {
  font-size: clamp(30px, 5vw, 38px);
  font-weight: 800;
  letter-spacing: -1.5px;
  color: #4A172C;
}

.page-header h1 span {
  color: #8A465C;
}

.subtitle {
  color: #76505A;
  font-size: 12px;
  margin-top: 8px;
}

/* Calculator card */

.calculator {
  width: 100%;
  max-width: 310px;
  padding: 17px;
  border-radius: 21px;
  background: linear-gradient(145deg, #F5EBDD, #E8D8C3);
  border: 1px solid #D9B99B;
  box-shadow: 0 15px 35px rgba(74, 23, 44, 0.15);
}

/* Calculator top section */

.calculator-top {
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-size: 8px;
  font-weight: 700;
  letter-spacing: 2px;
  color: #76505A;
  margin-bottom: 12px;
}

.ready {
  color: #722F46;
}

/* Display screen */

.display {
  width: 100%;
  min-height: 78px;
  background: #4A172C;
  border: 1px solid #722F46;
  border-radius: 13px;
  margin-bottom: 12px;
  padding: 18px 13px;

  display: flex;
  justify-content: flex-end;
  align-items: center;

  text-align: right;
  color: #FFFFFF;
  font-size: clamp(22px, 6vw, 30px);
  font-weight: 600;

  overflow-wrap: anywhere;
  overflow: hidden;
}

/* Button arrangement */

.buttons {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 8px;
}

/* Common button style */

button {
  height: 48px;
  border: 1px solid #D9B99B;
  border-radius: 11px;

  background: #E8D8C3;
  color: #4A172C;

  font-family: 'Poppins', sans-serif;
  font-size: 15px;
  font-weight: 600;

  cursor: pointer;
  transition: all 0.2s ease;
}

/* Button hover effect */

button:hover {
  background: #D9B99B;
  transform: translateY(-2px);
  box-shadow: 0 4px 10px rgba(74, 23, 44, 0.12);
}

/* Button click effect */

button:active {
  transform: scale(0.95);
}

/* Clear, delete and percentage buttons */

.special {
  background: #D9B99B;
  color: #4A172C;
  border-color: #C9A789;
}

.special:hover {
  background: #CFAD8D;
}

/* Operator buttons */

.operator {
  background: #722F46;
  color: #FFFFFF;
  border-color: #722F46;
}

.operator:hover {
  background: #8A465C;
}

/* Equal button */

.equal {
  background: #4A172C;
  color: #F5EBDD;
  border-color: #4A172C;
  font-size: 19px;
  font-weight: 800;
}

.equal:hover {
  background: #722F46;
}

/* Calculator tip */

.tip {
  text-align: center;
  color: #76505A;
  font-size: 8px;
  margin-top: 13px;
}

/* Footer section */

.footer {
  text-align: center;
  margin-top: 25px;
  color: #76505A;
  font-size: 9px;
  line-height: 2;
}

.footer-line {
  width: 35px;
  height: 3px;
  background: #8A465C;
  border-radius: 10px;
  margin: 0 auto 10px;
}

.footer span {
  color: #4A172C;
  font-weight: 700;
}

/* Responsive design for mobile */

@media (max-width: 400px) {

  .app {
    padding: 25px 15px;
  }

  .calculator {
    max-width: 100%;
    padding: 15px;
  }

  .buttons {
    gap: 7px;
  }

  button {
    height: 46px;
    font-size: 14px;
  }

  .page-header h1 {
    font-size: 29px;
  }

}

```
index.css:
```

@import url('https://fonts.googleapis.com/css2?family=Poppins:wght@400;500;600;700;800&display=swap');

/* General settings */

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

html,
body,
#root {
  min-height: 100%;
  width: 100%;
}

body {
  font-family: 'Poppins', sans-serif;
}

/* Main background */

.app {
  min-height: 100vh;
  width: 100%;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 35px 20px;
  background: #FFFFFF;
  color: #4A172C;
}

/* Heading section */

.page-header {
  text-align: center;
  margin-bottom: 26px;
}

.tagline {
  font-size: 10px;
  font-weight: 700;
  letter-spacing: 3px;
  color: #8A465C;
  margin-bottom: 10px;
}

.page-header h1 {
  font-size: clamp(30px, 5vw, 38px);
  font-weight: 800;
  letter-spacing: -1.5px;
  color: #4A172C;
}

.page-header h1 span {
  color: #8A465C;
}

.subtitle {
  color: #76505A;
  font-size: 12px;
  margin-top: 8px;
}

/* Calculator card */

.calculator {
  width: 100%;
  max-width: 310px;
  padding: 17px;
  border-radius: 21px;
  background: linear-gradient(145deg, #F5EBDD, #E8D8C3);
  border: 1px solid #D9B99B;
  box-shadow: 0 15px 35px rgba(74, 23, 44, 0.15);
}

/* Calculator top section */

.calculator-top {
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-size: 8px;
  font-weight: 700;
  letter-spacing: 2px;
  color: #76505A;
  margin-bottom: 12px;
}

.ready {
  color: #722F46;
}

/* Display screen */

.display {
  width: 100%;
  min-height: 78px;
  background: #4A172C;
  border: 1px solid #722F46;
  border-radius: 13px;
  margin-bottom: 12px;
  padding: 18px 13px;

  display: flex;
  justify-content: flex-end;
  align-items: center;

  text-align: right;
  color: #FFFFFF;
  font-size: clamp(22px, 6vw, 30px);
  font-weight: 600;

  overflow-wrap: anywhere;
  overflow: hidden;
}

/* Button arrangement */

.buttons {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 8px;
}

/* Common button style */

button {
  height: 48px;
  border: 1px solid #D9B99B;
  border-radius: 11px;

  background: #E8D8C3;
  color: #4A172C;

  font-family: 'Poppins', sans-serif;
  font-size: 15px;
  font-weight: 600;

  cursor: pointer;
  transition: all 0.2s ease;
}

/* Button hover effect */

button:hover {
  background: #D9B99B;
  transform: translateY(-2px);
  box-shadow: 0 4px 10px rgba(74, 23, 44, 0.12);
}

/* Button click effect */

button:active {
  transform: scale(0.95);
}

/* Clear, delete and percentage buttons */

.special {
  background: #D9B99B;
  color: #4A172C;
  border-color: #C9A789;
}

.special:hover {
  background: #CFAD8D;
}

/* Operator buttons */

.operator {
  background: #722F46;
  color: #FFFFFF;
  border-color: #722F46;
}

.operator:hover {
  background: #8A465C;
}

/* Equal button */

.equal {
  background: #4A172C;
  color: #F5EBDD;
  border-color: #4A172C;
  font-size: 19px;
  font-weight: 800;
}

.equal:hover {
  background: #722F46;
}

/* Calculator tip */

.tip {
  text-align: center;
  color: #76505A;
  font-size: 8px;
  margin-top: 13px;
}

/* Footer section */

.footer {
  text-align: center;
  margin-top: 25px;
  color: #76505A;
  font-size: 9px;
  line-height: 2;
}

.footer-line {
  width: 35px;
  height: 3px;
  background: #8A465C;
  border-radius: 10px;
  margin: 0 auto 10px;
}

.footer span {
  color: #4A172C;
  font-weight: 700;
}

/* Responsive design for mobile */

@media (max-width: 400px) {

  .app {
    padding: 25px 15px;
  }

  .calculator {
    max-width: 100%;
    padding: 15px;
  }

  .buttons {
    gap: 7px;
  }

  button {
    height: 46px;
    font-size: 14px;
  }

  .page-header h1 {
    font-size: 29px;
  }

}

```
main.jsx:
```

import React from "react";
import ReactDOM from "react-dom/client";
import App from "./App.jsx";
import "./index.css";

ReactDOM.createRoot(document.getElementById("root")).render(
  <React.StrictMode>
    <App />
  </React.StrictMode>
);

```

## OUTPUT

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/407ddf28-39c4-463f-bef1-5591f3efa2b0" />


## RESULT
The program for developing a simple calculator in React.js is executed successfully.
