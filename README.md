# Using-venv-for-python

How to safely have multiple Python in your development environment versions using venv

1️⃣ Create your project folder

mkdir ~/projects/myproject

cd ~/projects/myproject

2️⃣ Create a virtual environment

You have two main options:

Option A — Using system Python

python3 -m venv .venv

This creates a .venv folder in your project.

Activate it:

source .venv/bin/activate

Your shell prompt will now show (.venv) — meaning you’re inside the environment.

Option B — Using pyenv for a specific Python version

If you want a specific Python version (say 3.12.4):

pyenv install 3.12.4

pyenv local 3.12.4

python -m venv .venv

source .venv/bin/activate


Now your venv is tied to that exact Python version, even if your system Python changes.

3️⃣ Install your dependencies
Once inside the venv:

pip install --upgrade pip

pip install requests flask  # example packages

Save them to requirements.txt:

pip freeze > requirements.txt

4️⃣ Deactivate when done

deactivate

5️⃣ Reactivate later

When you return to the project:

cd ~/projects/myproject

source .venv/bin/activate

💡 Tip: If you want VS Code to detect this venv in WSL:
	
  1. Open the folder in VS Code (with code . from WSL).
	
  2. Press Ctrl+Shift+P → Python: Select Interpreter → pick the .venv one.

OR

If you have already created a venv in outside terminal already, when you run your code, VS Code automatically runs a pynv shell to your local python version -

pyenv shell 3.13.0

~/.pyenv/versions/3.13.0/bin/python ~/learnPython/sample.py

Hello world!
