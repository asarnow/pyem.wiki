# **Deprecated**
*These instructions are no longer preferred. Please use the [up-to-date instructions](https://github.com/asarnow/pyem/wiki/Install-pyem) instead.*

**Use these instructions only if EMAN2.2 is the sole available Python distribution in your environment!**

# EMAN2 as a library
EMAN is a popular software suite for electron microscopy. It is built around `EMAN2` and `sparx` Python libraries, which are themselves very useful in developing new software tools for EM. Pyem has relies extensively on functionality provided by the `EMAN2` and `sparx` modules.

Unfortunately, compiling EMAN2 and installing it in an existing Python environment is rather involved. Instead, we recommend using pyem with the Python distribution included with the EMAN2 binaries.

# EMAN2 Python environment
As of version 2.2, EMAN2 ships as a full-blown Python environment suitable for general use and Python development. Just add EMAN2 to your path, perhaps by adding the following to your `.bashrc`. 

```
EMAN2DIR=/path/to/EMAN2.2
export PATH=$EMAN2DIR/bin:$PATH
```

# Install dependencies
Because EMAN2.2 includes `pip`, you can now immediately install any packages your code requires within the EMAN2 Python distribution. To install pyem:

```
git clone https://github.com/asarnow/pyem.git
cd pyem
pip install -e .
```

At this point you can add the Pyem command line programs to your PATH, or call them in-place.