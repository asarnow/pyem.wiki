If you are already using conda, skip to "create a new conda environment."

# Install Miniconda3

First download and install the latest Miniconda distribution:

    wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86.sh
    bash Miniconda3-latest-Linux-x86.sh

Choose an installation location for Miniconda and accept the license agreement. Don't add the suggested line to your `.bashrc` unless you are sure you want this Miniconda to be your default conda. If you **do** modify your `.bashrc`, make sure you open a new terminal in order to read your new `.bashrc`.

Assuming you don't modify your `.bashrc`, make sure you have no `PYTHONPATH` variable and then source the Miniconda profile.

    unset PYTHONPATH
    . /path/to/miniconda/etc/profile.d/conda.sh

# Create a new conda environment

Now create a new conda environment for pyem, and install the dependencies: 

    conda create -n pyem
    conda activate pyem
    conda install numpy scipy matplotlib seaborn numba pandas natsort
    conda install -c conda-forge pyfftw healpy pathos starfile

# Install pyem

Finally, clone and install pyem:

    git clone https://github.com/asarnow/pyem.git
    cd pyem
    pip install --no-dependencies -e .

The `-e` flag will install pyem using a link, so that if the pyem repo is updated or you edit the code, you won't need to reinstall. It will also save us potential headaches with cached python files.

You can now run the pyem programs (all `.py` files in the top level of the repository) using their absolute paths, or by adding them to your `PATH` environment variable. I recommend making symbolic links from your personal `~/bin` or `~/local/bin` directory:

    cd ~/bin
    ln -s /path/to/pyem/*.py -t .
