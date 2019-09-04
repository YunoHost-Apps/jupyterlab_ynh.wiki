Welcome to the jupyterlab_ynh wiki!

To generate configs files, go to the folder `/opt/$app` (`jupyterlab` for the first instance, `jupyterlab__2` for the second...) and run:

```
sudo pipenv run jupyterhub --generate-config
```

The file jupyterhub_config.py will be created in the current directory

```
sudo pipenv run jupyter notebook --generate-config
```

The file jupyter_notebook_config.py will be created here: `/root/.jupyter/jupyter_notebook_config.py`