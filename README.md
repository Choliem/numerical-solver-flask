# Numerical Solver Web App 🧮

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue?logo=python&logoColor=white)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/Framework-Flask-green?logo=flask&logoColor=white)](https://flask.palletsprojects.com/)
[![SymPy](https://img.shields.io/badge/Library-SymPy-orange)](https://www.sympy.org/)

A high-performance web-based calculator for solving numerical analysis problems. Built to provide transparency in mathematical computations, this application visualizes step-by-step iterations for root-finding algorithms and matrix eliminations.

## 🚀 Key Features

### 1. Root Finding (Non-Linear Equations)

* **Algorithms:** Bisection Method & Newton-Raphson.
* **Automatic Differentiation:** Leverages `SymPy` to automatically calculate derivatives ($f'(x)$) for Newton's method, eliminating manual input errors.
* **Convergence Analysis:** Displays a detailed iteration table with error tracking ($|x_{new} - x_{old}|$).

### 2. Linear System Solver (SPL)

* **Algorithm:** Gauss-Jordan Elimination.
* **Robustness:** Implements **Partial Pivoting** to handle diagonal zeros and reduce numerical instability.
* **Step-by-Step Visualization:** Shows the transformation of the augmented matrix at every step (Normalization & Elimination).

## 🛠️ Tech Stack

* **Backend:** Python (Flask), SymPy (Symbolic Math), NumPy concepts.
* **Frontend:** HTML5, Tailwind CSS (via CDN for responsive UI).
* **Architecture:** RESTful API style where the frontend communicates with Python endpoints via JSON.

## 📦 Installation & Usage

1. **Clone the repository**

    ```bash
    git clone [https://github.com/USERNAME_ANDA/numerical-solver-flask.git](https://github.com/USERNAME_ANDA/numerical-solver-flask.git)
    cd numerical-solver-flask
    ```

2. **Create a Virtual Environment**

    ```bash
    # Windows
    python -m venv .venv
    .\.venv\Scripts\activate

    # Mac/Linux
    python3 -m venv .venv
    source .venv/bin/activate
    ```

3. **Install Dependencies**

    ```bash
    pip install -r requirements.txt
    ```

4. **Run the Application**

    ```bash
    python app.py
    ```

5. **Access the App**
    Open your browser and navigate to `http://127.0.0.1:5000`

## 🧪 Test Cases for Verification

To verify the accuracy of the algorithms, you can use the following test cases:

| Module | Input Function / Matrix | Parameters | Expected Result |
| :--- | :--- | :--- | :--- |
| **Newton-Raphson** | `exp(-x) - x` | $x_0 = 0$ | $x \approx 0.56714$ |
| **Bisection** | `x**2 - 4` | $a=0, b=5$ | $x = 2.000$ |
| **Gauss-Jordan** | `2x + y = 5` <br> `x + y = 3` | Matrix $2\times2$ | $x=2, y=1$ |

## 👨‍💻 Authors

* **David Kristian Susanto**
* **Nicholas Liemotto**

---