# Installation

`basd` is not yet on PyPi. The only way to use this package currently is to clone this git repo and install using the setup.py file. This is actually quite easy. First, cloned this repo:

    git clone https://github.com/JGCRI/basd

Next, create and activate a virtual environment:

    conda create -n basd_env python=3.9
    conda activate basd_env

Finally, run the setup.py script (developer mode optional):

    python setup.py develop

### Notes for Windows users:
`esmpy` is a dependency of `xesmf` and thus `basd`, which is not available on Windows. Thus we suggest using a cluster running Linux, or use a Linux subsystem, or Docker.

In the future we plan to make the `xesmf` dependency optional, and thus open up the package to all operating systems.