# Development Environment Setup

## Install the essentials
- Install a current stable Python 3 release from https://www.python.org/downloads/.
- Install Visual Studio Code from https://code.visualstudio.com/.
- Install Git from https://git-scm.com/downloads.
- Create or sign in to GitHub at https://github.com/.

## Verify installations
Open PowerShell or a terminal and run:

```bash
python --version
git --version
```

On some Windows systems, use `py --version` if `python` is not on PATH.

## Create a project and virtual environment

```bash
mkdir ai-learning
cd ai-learning
python -m venv .venv
```

Activate on Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

Activate on macOS/Linux:

```bash
source .venv/bin/activate
```

Install a package and save dependencies:

```bash
python -m pip install --upgrade pip
python -m pip install numpy pandas
python -m pip freeze > requirements.txt
```

## Git identity
Set the name and email you want associated with your commits. Use an email connected to GitHub or GitHub's private noreply address if you prefer privacy.

```bash
git config --global user.name "Your Name"
git config --global user.email "YOUR_EMAIL"
git config --global init.defaultBranch main
```

Do not put passwords or access tokens in Git configuration or source files. GitHub authentication is handled through a browser sign-in, credential manager, or SSH key.
