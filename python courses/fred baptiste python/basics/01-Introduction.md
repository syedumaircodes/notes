# Introduction to Python

Python is a multi-purpose programming language created by Guido Van Rossum in 1989, Python 3 is the current major version and used in almost every type of software development.

## Virtual Environments

Python has a massive package ecosystem, on systems like linux and mac installing packages globally tends to break your system as your OS and project might requires different versions of the same package.

Virtual environments solve this by letting you isolate your project dependencies. Instead of sharing a single global Python folder, you create a lightweight, self-contained Python directory for every project you work on.


```bash
#Mac and Linux
python3 -m venv env
source env/bin/activate

# Windows
python -m venv env
env\Scripts\activate
```

> Once activated, your terminal prompt will change to show (env) at the beginning of the line. Any packages you install using pip from this point on will stay locked inside that specific folder. 

## Installing Packages

Most Python projects rely on third-party libraries and pip is Python's built-in package manager. It pulls libraries directly from the Python Package Index (PyPI), which is the official public repository.

```bash
pip install <package name>
```

You can pin packages to a certain version across your project if a new version introduces a breaking change.


``` bash
pip install <package name>==2.31.0
```

You can also create a `requirements.txt` file and list all your dependencies so new deployments already know what should be installed before running the program.

---
