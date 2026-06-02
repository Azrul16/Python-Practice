# 🐍 Python Practice Workspace

Welcome to your Python practice workspace! This repository is designed to be a clean, structured environment for learning, experimenting, and mastering Python. Whether you are practicing core concepts, building small scripts, or exploring advanced libraries, this workspace is set up to support your journey.

---

## 🚀 Getting Started

### 📋 Prerequisites
Ensure you have the following installed on your system:
* **Python 3.10+** (Recommended)
* **VS Code** (or your preferred IDE)

### 🛠️ Setting Up Your Environment
1. **Clone or Open this workspace** in VS Code.
2. **Create a virtual environment** to keep your dependencies isolated:
   ```bash
   # Create a virtual environment
   python -m venv .venv
   
   # Activate the virtual environment
   # On Windows (PowerShell):
   .venv\Scripts\Activate.ps1
   # On Windows (CMD):
   .venv\Scripts\activate.bat
   # On macOS/Linux:
   source .venv/bin/activate
   ```
3. **Upgrade pip**:
   ```bash
   python -m pip install --upgrade pip
   ```

---

## 📁 Suggested Directory Structure
As you write code, we recommend organizing your scripts and projects using a structured layout like this:

```text
python-practice/
├── .vscode/               # Editor configurations
├── 01_basics/             # Syntax, variables, loops, functions
├── 02_data_structures/    # Lists, dictionaries, tuples, sets, queues
├── 03_oop/                # Classes, inheritance, polymorphism, encapsulation
├── 04_advanced/           # Generators, decorators, async/await, context managers
└── projects/              # Mini-projects and application challenges
```

---

## 🔌 Recommended VS Code Extensions
This workspace comes pre-configured with recommended extensions to supercharge your development experience:
* 🐍 **Python** (`ms-python.python`): Rich support for Python, including features such as IntelliSense (Pylance), linting, debugging, code navigation, formatting, refactoring, variable explorer, and test explorer.
* 📦 **Python Environment Manager** (`ms-python.vscode-python-envs`): Easily view, create, and manage your Python virtual environments.

> [!TIP]
> When you open this folder in VS Code, you should see a prompt to install the recommended extensions. Installing them will enable seamless autocompletion and debugging!

---

## 🧪 Quick Test: Run Your First Script
To verify your environment is working:
1. Create a file named `hello.py`.
2. Add the following code:
   ```python
   def greet(name: str) -> str:
       return f"Hello, {name}! Welcome to Python practice."

   if __name__ == "__main__":
       print(greet("Developer"))
   ```
3. Run the script from your terminal:
   ```bash
   python hello.py
   ```

---

## 📚 Learning Resources
* [Official Python Documentation](https://docs.python.org/3/) - The definitive guide and reference.
* [Python Tutorial](https://docs.python.org/3/tutorial/index.html) - An excellent starting point for beginners.
* [Real Python](https://realpython.com/) - High-quality tutorials and deep dives.
