# 🛠️ Developer Environment Setup Guide 

A step-by-step guide to set up your development environment on Windows, including VS Code, Python, Git, GitHub, and running your first Python application.

---

## Table of Contents

1. [Install Visual Studio Code (VS Code)](#1-install-visual-studio-code-vs-code)
2. [Install Python 3.12.7](#2-install-python-3127)
3. [Create a New GitHub Account](#3-create-a-new-github-account)
   - [3.1 Install Git for Windows & Test Git Version](#31-install-git-for-windows--test-git-version)
   - [3.2 Create a Hello World Python App with Virtual Environment](#32-create-a-hello-world-python-app-with-virtual-environment)

---

## 1. Install Visual Studio Code (VS Code)

Visual Studio Code is a free, lightweight, and powerful code editor made by Microsoft.

### Step 1: Download VS Code

1. Open your web browser and go to the official VS Code website:
   👉 [https://code.visualstudio.com/](https://code.visualstudio.com/)
2. Click the big blue **"Download for Windows"** button.
3. The installer file (e.g., `VSCodeUserSetup-x64-*.exe`) will be downloaded to your `Downloads` folder.

### Step 2: Run the Installer

1. Open your `Downloads` folder and **double-click** the downloaded `.exe` file.
2. If prompted by Windows with "Do you want to allow this app to make changes?", click **Yes**.

### Step 3: Follow the Setup Wizard

1. **License Agreement** – Read the agreement, select **"I accept the agreement"**, then click **Next**.
2. **Select Destination Location** – Leave the default path as-is and click **Next**.
3. **Select Start Menu Folder** – Leave the default and click **Next**.
4. **Select Additional Tasks** – ✅ Recommended: Check the following options:
   - ✅ Add "Open with Code" action to Windows Explorer file context menu
   - ✅ Add "Open with Code" action to Windows Explorer directory context menu
   - ✅ Register Code as an editor for supported file types
   - ✅ Add to PATH (important so you can open VS Code from the terminal)
5. Click **Next**, then click **Install**.
6. Once installation is complete, check **"Launch Visual Studio Code"** and click **Finish**.

### Step 4: Verify VS Code is Working

1. VS Code should open automatically.
2. You can also open it anytime from the **Start Menu** by searching for `Visual Studio Code`.
3. Optionally, install the **Python extension** inside VS Code:
   - Click the **Extensions** icon on the left sidebar (or press `Ctrl+Shift+X`).
   - Search for `Python` (by Microsoft).
   - Click **Install**.

---

## 2. Install Python 3.12.7

Python is a popular, beginner-friendly programming language.

### Step 1: Download Python 3.12.7

1. Open your browser and go to the official Python downloads page:
   👉 [https://www.python.org/downloads/release/python-3127/](https://www.python.org/downloads/release/python-3127/)
2. Scroll down to the **"Files"** section.
3. Click on **"Windows installer (64-bit)"** to download the installer.
   > 💡 If you're unsure whether your PC is 32-bit or 64-bit, right-click **This PC** → **Properties** to check. Most modern computers are 64-bit.

### Step 2: Run the Installer

1. Open your `Downloads` folder and **double-click** `python-3.12.7-amd64.exe`.
2. On the first screen of the installer:
   - ✅ **IMPORTANT:** Check **"Add python.exe to PATH"** at the bottom of the screen.
   - Then click **"Install Now"** (recommended option).

### Step 3: Complete the Installation

1. Windows may ask for permission — click **Yes**.
2. Wait for the installation to complete.
3. When you see **"Setup was successful"**, click **Close**.

### Step 4: Verify Python Installation

1. Press `Windows + R`, type `cmd`, and press **Enter** to open Command Prompt.
2. Type the following command and press **Enter**:

```bash
python --version
```

3. You should see output like:

```
Python 3.12.7
```

4. Also verify `pip` (Python's package manager) is installed:

```bash
pip --version
```

You should see something like `pip 24.x.x from ...`.

---

## 3. Create a New GitHub Account

GitHub is a platform to host, share, and collaborate on code using Git version control.

### Step 1: Go to GitHub

1. Open your browser and navigate to:
   👉 [https://github.com/](https://github.com/)

### Step 2: Sign Up

1. Click the **"Sign up"** button in the top-right corner.
2. Enter your **email address** and click **Continue**.
3. Create a strong **password** and click **Continue**.
4. Choose a unique **username** (this will be your public GitHub identity) and click **Continue**.
5. Choose whether you want to receive product announcements, then click **Continue**.
6. Complete the **"verify you're a human"** puzzle.
7. Click **"Create account"**.

### Step 3: Verify Your Email

1. GitHub will send a verification code to your email.
2. Check your inbox, copy the code, and paste it into GitHub.
3. You'll be taken through a brief onboarding — you can skip or complete it as preferred.

✅ Your GitHub account is now created!

---

## 3.1 Install Git for Windows & Test Git Version

Git is a version control system that lets you track changes in your code and collaborate with others.

### Step 1: Download Git for Windows

1. Go to the official Git website:
   👉 [https://git-scm.com/download/win](https://git-scm.com/download/win)
2. The download should start automatically. If not, click **"Click here to download"**.
3. The file will be named something like `Git-2.x.x-64-bit.exe`.

### Step 2: Run the Git Installer

1. **Double-click** the downloaded `.exe` file.
2. Click **Yes** if prompted by Windows.

### Step 3: Follow the Setup Wizard

Work through the installer screens with these all the defauult recommended settings. Just click Next button for all.


4. Once installation is complete, click **Finish**.

### Step 4: Test the Git Installation

1. Open **Command Prompt** (`Windows + R` → type `cmd` → press **Enter**) or open a new terminal in VS Code (`Ctrl + `` ` ``).
2. Type the following command:

```bash
git --version
```

3. You should see output similar to:

```
git version 2.47.0.windows.1
```

✅ Git is successfully installed!

### Step 5: Configure Git with Your Identity

Before using Git, set your name and email (use the same email as your GitHub account):

```bash
git config --global user.name "Your Name"
git config --global user.email "youremail@example.com"
```

Verify the configuration:

```bash
git config --list
```

---

## 3.2 Create a Hello World Python App with Virtual Environment

Now let's create a simple Python project with a virtual environment — a best practice for keeping project dependencies isolated.

### Step 1: Create a Project Folder

1. Open **File Explorer** and navigate to where you want to create your project (e.g., `Documents`).
2. Create a new folder named `hello-world-app`.
3. Open **VS Code**.
4. Go to **File → Open Folder**, select `hello-world-app`, and click **Select Folder**.

### Step 2: Open the Integrated Terminal in VS Code

1. In VS Code, press `Ctrl + `` ` `` (backtick) to open the integrated terminal.
2. The terminal should open at the bottom of the screen, pointing to your `hello-world-app` folder.

### Step 3: Create a Virtual Environment

A virtual environment creates an isolated space for your project's Python packages.

In the VS Code terminal, run:

```bash
python -m venv venv
```

This creates a folder called `venv` inside your project directory.

### Step 4: Activate the Virtual Environment

Still in the VS Code terminal, run:

```bash
venv\Scripts\activate
```

After activation, your terminal prompt will change to show `(venv)` at the beginning, like:

```
(venv) C:\Users\YourName\Documents\hello-world-app>
```

> 💡 **Note:** If you get a script execution error, run this first:
> ```bash
> Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
> ```
> Then try the activate command again.

### Step 5: Create the Hello World Python File

1. In VS Code, click the **New File** icon in the Explorer sidebar (or press `Ctrl+N`).
2. Name the file `hello.py`.
3. Add the following code:

```python
# Hello World Python Application
print("Hello, World!")
print("Welcome to Python programming!")
```

4. Save the file with `Ctrl+S`.

### Step 6: Run the Python File

In the VS Code terminal (make sure `(venv)` is still showing), run:

```bash
python hello.py
```

You should see the following output:

```
Hello, World!
Welcome to Python programming!
```

✅ Your first Python application is running successfully!

### Step 7: Deactivate the Virtual Environment (When Done)

When you're finished working, deactivate the virtual environment by running:

```bash
deactivate
```

The `(venv)` prefix will disappear from your terminal prompt.

---

## 📁 Project Structure Overview

After completing all the steps, your project folder should look like this:

```
hello-world-app/
│
├── venv/               # Virtual environment folder (auto-generated)
│   ├── Scripts/
│   ├── Lib/
│   └── ...
│
└── hello.py            # Your Hello World Python script
```

---

## ✅ Summary Checklist

- [ ] VS Code installed and Python extension added
- [ ] Python 3.12.7 installed and accessible via terminal
- [ ] GitHub account created and email verified
- [ ] Git installed and version confirmed with `git --version`
- [ ] Git configured with your name and email
- [ ] `hello-world-app` project folder created
- [ ] Virtual environment created and activated
- [ ] `hello.py` created and runs successfully

---

## 🆘 Troubleshooting Tips

**`python` is not recognized as a command:**
→ Reinstall Python and make sure to check **"Add python.exe to PATH"** during setup.

**`git` is not recognized as a command:**
→ Reinstall Git and choose the option to add Git to the system PATH.

**Virtual environment won't activate (PowerShell policy error):**
→ Run `Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser` in PowerShell.

**VS Code doesn't detect the Python interpreter:**
→ Press `Ctrl+Shift+P`, search for `Python: Select Interpreter`, and choose the one inside your `venv\Scripts\` folder.

---

*Happy Coding! 🚀*
