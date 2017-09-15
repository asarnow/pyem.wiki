Although pyem requires EMAN2 libraries for certain functionality (primarily in `projection_subtraction.py`), the more frequently used metadata handling programs will work perfectly well with your system Python, no EMAN2 needed.

To install:

```
git clone https://github.com/asarnow/pyem.git
cd pyem
pip install -r requirements.txt
python setup.py install
```

To update:

```
cd pyem
git fetch origin && git merge origin/master
python setup.py install
```

The pyem utilities `csparc2star.py` and `pyem/star.py` can be added to the PATH. The simplest way is to create symbolic links in your `$HOME/bin` or `/usr/local/bin` directory that point to these files or other pyem programs. This way, the programs can be run from any working directory, and no additional actions will be required to update.