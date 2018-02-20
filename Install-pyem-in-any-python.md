After configuring the desired Python environment, you can install pyem and its dependencies in one command.

    pip install git+https://github.com/asarnow/pyem

If you want your own copy of the pyem repository, you clone the repo and install using an egg-link.

    git clone https://github.com/asarnow/pyem.git
    cd pyem
    pip install -e .

The link will propagate updates or modifications without reinstalling.