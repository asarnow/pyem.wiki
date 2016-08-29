# Using EMAN2 as a library
EMAN is a popular software suite for electron microscopy. It is built around `EMAN2` and `sparx` Python libraries, which are themselves very useful in developing new software tools for EM. Pyem has relies extensively on functionality provided by the `EMAN2` and `sparx` modules.

Unfortunately, compiling EMAN2 and installing it in an existing Python environment is rather involved. Instead, we recommend enhancing the Python distribution included with the EMAN2 binaries, so that it functions as a full-blown Python environment.

# Turn EMAN2's Python into a virtual environment
The first step is to alter EMAN2's Python to function like a [virtual environment](https://virtualenv.pypa.io/en/stable/).

```
cd EMAN2/bin  # Include path to the EMAN2 installation.
wget http://github.com/asarnow/pyem/  # Download the activation BASH script.
chmod 775 activate  # Make the script executable.
```

You can now switch to EMAN2's Python using `. EMAN2/bin/activate` (or `source EMAN2/bin/activate`), and switch back to the system Python using `deactivate`.

# Install setuptools and update pip
EMAN2's Python doesn't ship with setuptools.

```
EMAN2/bin/activate
easy_install pip
EMAN2/Python/bin/pip install --upgrade pip
```

# Install dependencies
```
EMAN2/Python/bin/pip install numpy scipy matplotlib seaborn pandas
pip install git+https://github.com/uqfoundation/pathos
```