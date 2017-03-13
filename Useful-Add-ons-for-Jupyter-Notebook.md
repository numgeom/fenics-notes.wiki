# Useful Add-ons for Jupyter Notebook

## Install LaTeX Environments: [jupyter_latex_envs](https://pypi.python.org/pypi/jupyter_latex_envs)
If you want to use numbered equations, theorems inside Jupyter Notebook, you might want to use the `jupyter_latex_envs` package for this purpose.

To install `jupyter_latex_envs`, run the following commands in a terminal:
```
conda install jupyter_latex_envs
jupyter nbextension install --user --py latex_envs
jupyter nbextension enable --user --py latex_envs
```

Note that this installation is on a user-level. More information about the environment can be found [here](https://rawgit.com/jfbercher/jupyter_latex_envs/master/src/latex_envs/static/doc/documentation.pdf).

## Spellchecker for Jupyter Notebook: [calico-spell-check](https://bitbucket.org/ipre/calico)
If you make extensive use of Jupyter Notebook, you may want to enable spellcheker in Jypter Notebook, but unfortunately, it is missing. One such tool is provided by the calico, which you can install by running the following commands in a terminal:
```
jupyter nbextension install --user https://bitbucket.org/ipre/calico/downloads/calico-spell-check-1.0.zip
jupyter nbextension install --user https://bitbucket.org/ipre/calico/downloads/calico-document-tools-1.0.zip
jupyter nbextension install --user https://bitbucket.org/ipre/calico/downloads/calico-cell-tools-1.0.zip
jupyter nbextension enable --user calico-spell-check
```
Now start a new python notebook. If everything goes well, you should see a new “check” (v) icon at the end of the toolbar. ( (Thanks to [this blog](http://www.simulkade.com/posts/2015-04-07-spell-checking-in-jupyter-notebooks.html#) for the instructions.)
