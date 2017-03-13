# Setup Jupyter Notebook to use FEniCS Notes

The `FEniCS Notes` requires FEniCS and some extensions of the Jupyter Notebook. The [default installation guide](https://fenicsproject.org/download/) for FEnics is too sketchy and overly simplified for our purpose. This guide provides some best practices in preparing FEniCS and Jupyter Notebook to use the fenics-notes.

In general, it is the best to use FEniCS Notes on Linux or Mac. If you use Windows, some hints can be found at the end of this instruction.

## Installation Using Anaconda on Linux or Mac

The best way to install FEniCS is to use the `conda` package manager in the Anaconda distribution. This is because you will be able to use the Anaconda software stack, such as `SciPy`, `IPython`, `Jupyter Notebook`, etc. It would also make it easier to utilize other packages distributed by [conda-forge](https://conda-forge.github.io/), such as the meshing package `mshr`, and to use other Python libraries in conjunction of FEniCS.

There are also two basic steps:

## Step 1: [Install Anaconda](https://repo.continuum.io/archive/index.html).
We recommend you to install the version with Python 3.x. (At the time of this writing, the latest version is Anaconda 4.3.1 for Python 3.6). We will assume that you would install the package only for yourself so that later installations would not require administrator privileges.

After your installation, make sure the path is set up correctly so that `conda` is in the search path. You can check running the command in a terminal, 
```
which conda
```
and it should return `<YourHomeDirectory>/anaconda/bin/conda`.

## Step 2: Install `fenics` using `conda`

Now, you will install `fenics` and its meshing tool `mshr`. At the time of this writing, `mshr` is a separate package in conda-forge, but it is a necessity. This is done by running the following two commands in a terminal:
```
conda config --add channels conda-forge
conda create -n fenicsproject mshr
```
The first command informs `conda` to use `conda-forge`. The second command creates a new environment called "fenicsproject" under conda, and to install `mshr` and all its dependencies (including `fenics`) under `~/anaconda/envs/fenicsproject`. A new environment is necessary because some packages in the fenics distribution are incompatible with the default Anaconda distribution.

If the installation was successful, you can then run the command in a terminal:
```
source activate fenicsproject
```
to switch to the environment specific to the fenicsproject for that terminal. Then you can run Python programs that use `fenics` and `mshr`. To deactivate `fenics`, run the following command in the terminal:
```
source deactivate fenicsproject
```
## Step 3: Make `fenics` work in Jupyter Notebook
The approach above does not allow you to use fenics in IPython and Jupyter Notebook. To do this, you need to make sure that the Python versions in conda and fenics are the same by running the following commands in the terminal:
```
~/anaconda/envs/fenicsproject/bin/python
~/anaconda/bin/python --version
```
Suppose they are both version 3.6.0, you can activate the fenicsproject by setting the following environment variables in your `bash` (whatever shell that you use):
```
export PATH=~/anaconda/envs/fenicsproject/bin:~/anaconda/bin:$PATH
export PYTHONPATH=:~/anaconda/envs/fenicsproject/lib/python3.6/site-packages
```
If they are different, you would need to reinstall python in conda. For example, if Python under fenicsprojects is version 3.5.0 but that in the default conda environment is version 3.6.0, you can downgrade conda to version 3.5.0 by running the following command in a terminal:
```
conda install python=3.5.0
```
and then set the environment variables to
```
export PATH=~/anaconda/envs/fenicsproject/bin:~/anaconda/bin:$PATH
export PYTHONPATH=:~/anaconda/envs/fenicsproject/lib/python3.5/site-packages
```
Now run `jupyter-notebook`, you will be able to import `fenics` and `mshr` in Jupyer Notebook. Similarly, you can use fenics in `ipython`, `Spyder`, etc.

## Install LaTeX Environments: [jupyter_latex_envs](https://pypi.python.org/pypi/jupyter_latex_envs)
The FEniCS Notes makes extensive use of LaTeX, beyond that is natively supported by Jupyter Notebook. We use the `jupyter_latex_envs` package for this purpose.

To install `jupyter_latex_envs`, there are three simple steps:
**Step 1**: Install the package
```conda install jupyter_latex_envs```
**Step 2**: Install the notebook extension 
```jupyter nbextension install --user --py latex_envs```
**Step 3**: Enable the extension
	jupyter nbextension enable --user --py latex_envs

Note that this installation is on a user-level. More information about the environment can be found [here](https://rawgit.com/jfbercher/jupyter_latex_envs/master/src/latex_envs/static/doc/documentation.pdf).

## Install Other Recommended Software and Packages

### ParaView
For professional 3-D visualization of results from FEniCS, you are highly recommended to install [ParaView](http://www.paraview.org/) on your platform. You can download and install the software at <http://www.paraview.org/download/>.

### Spellchecker for Jupyter Notebook: [calico-spell-check](https://bitbucket.org/ipre/calico)
If you make extensive use of Jupyter Notebook, you may want to enable spellcheker in Jypter Notebook, but unfortunately, it is missing. One such tool is provided by the calico, which you can install by running the following commands in a terminal:
```
jupyter nbextension install --user https://bitbucket.org/ipre/calico/downloads/calico-spell-check-1.0.zip
jupyter nbextension install --user https://bitbucket.org/ipre/calico/downloads/calico-document-tools-1.0.zip
jupyter nbextension install --user https://bitbucket.org/ipre/calico/downloads/calico-cell-tools-1.0.zip
jupyter nbextension enable --user calico-spell-check
```
Now start a new python notebook. If everything goes well, you should see a new “check” (v) icon at the end of the toolbar. ( (Thanks to [this blog](http://www.simulkade.com/posts/2015-04-07-spell-checking-in-jupyter-notebooks.html#) for the instructions.)

## Installation FEniCS on Windows
Unfortunately, you cannot use FEniCS directly in Windows. This is because many underlying packages used by FEniCS (such as MPI, PETSc) are not (yet) natively supported on Windows.

I recommend you to use Linux instead. If you prefer to use Windows as the primary environment, the best way is to use a virtual machine, such as the free VMware Player or VirtualBox, both of which are free for non-commercial use. We recommend VMware Player, because it has better performance, and use an Ubuntu Linux distribution as the guest operating system. Within Ubuntu, you will have the option to use its native package manager to install fenics with the following commands:
```
sudo add-apt-repository ppa:fenics-packages/fenics
sudo apt-get update
sudo apt-get install --no-install-recommends fenics
sudo apt-get dist-upgrade
```

Another option is to install FEniCS using [Docker](https://www.docker.com/), which is a lightweight software container platform. However, you may experience difficulties when installing Docker on some Windows platforms, and the management of software contains in Docker is quite complicated. Also, the FEniCS images for Docker do not seem to be updated regularly. Therefore, we do not recommend using  Docker.