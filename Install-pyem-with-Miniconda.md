First download and install the latest Miniconda distribution:

    wget https://repo.continuum.io/miniconda/Miniconda2-latest-Linux-x86_64.sh
    bash Miniconda2-latest-Linux-x86_64.sh

Choose an installation location for Miniconda and accept the license agreement. Don't add the suggested line to your `.bashrc` unless you are sure you want this Miniconda to be your default python. If you **do** modify your `.bashrc`, make sure you open a new terminal in order to read your new `.bashrc`.

Assuming you don't modify your `.bashrc`, make sure you have no `PYTHONPATH` variable and then add Miniconda to the `PATH`. This is the same as the `.bashrc` line suggested by the installer.

    unset PYTHONPATH
    PATH=/path/to/miniconda2/bin/:$PATH

Now we can clone and install pyem.

    git clone https://github.com/asarnow/pyem.git
    cd pyem
    pip install -e .

Dependencies for pyem (listed in `requirements.txt` and `setup.py`) will be installed first. The `-e` flag will install pyem using a link, so that if the pyem repo is updated or you edit the code, you won't need to reinstall. It will also save us potential headaches with cached python files.

You can now run the pyem programs, either using their absolute paths, or by adding them to your `PATH` environment variable. I recommend making symbolic links from your personal `~/bin` or `~/local/bin` directory.

An alternative to modifying your path is to use the Miniconda `activate` script and `deactivate` function. Source the `activate` script to enter the Miniconda environment.

    . /path/to/miniconda2/bin/activate

Whenever you want to leave the Miniconda environment, source the `deactivate` script.

    . /path/to/miniconda2/bin/deactivate

Good luck!