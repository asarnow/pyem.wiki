# **Deprecated**
*These instructions are no longer preferred. Please use the [up-to-date instructions](https://github.com/asarnow/pyem/wiki/Install-pyem) instead.*

** Only use these instructions if EMAN2.1 is the only Python available distribution in your environment! **

# EMAN2 as a library
EMAN is a popular software suite for electron microscopy. It is built around `EMAN2` and `sparx` Python libraries, which are themselves very useful in developing new software tools for EM. Pyem has relies extensively on functionality provided by the `EMAN2` and `sparx` modules.

Unfortunately, compiling EMAN2 and installing it in an existing Python environment is rather involved. Instead, we recommend enhancing the Python distribution included with the EMAN2 binaries, so that it functions as a full-blown Python environment.

# EMAN2 Python virtual environment
The first step is to alter EMAN2's Python to function like a [virtual environment](https://virtualenv.pypa.io/en/stable/).

```
cd EMAN2/bin  # Include path to the EMAN2 installation.
wget https://github.com/asarnow/pyem/blob/master/activate  # Download the activation BASH script.
```

You can now switch to EMAN2's Python using `. EMAN2/bin/activate` (or `source EMAN2/bin/activate`), and switch back to the system Python using `deactivate`.

As a bonus, the activation script also configures PATH, etc. to run the EMAN2 binaries. Whenever the `(EMAN2)` command prompt string is present, all `e2*.py` programs will be available (`e2display.py`, etc.).

# Install setuptools and update pip
EMAN2's Python doesn't ship with setuptools or pip.

```
EMAN2/bin/activate
easy_install pip
EMAN2/Python/bin/pip install --upgrade pip
```

# Install dependencies
You can now install any packages your code requires EMAN2's Python's site-packages. To install pyem:

```
EMAN2/Python/bin/pip install numpy scipy matplotlib seaborn pandas
EMAN2/Python/bin/pip install git+https://github.com/uqfoundation/pathos
EMAN2/Python/bin/pip install git+https://github.com/asarnow/pyem
```

At this point you can use the Pyem command line programs and Pyem library modules after activating the EMAN2 virtual environment.