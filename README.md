# Conda
## Environment Management with Conda
### create conda environment
```
conda create --name <env_name>
```
### remove conda environment
```
conda remove --name <env_name> --all
```
### export conda environment to file
```
conda env export > environment.yml
```
### import conda environment from file
```
conda env create -f environment.yml
```
### list conda environments
```
conda env list
```
### activate conda environment
```
conda activate <workspace_name>
```
### deactivate conda environment
```
conda deactivate
```
## Package Management with Conda
### list conda packages
```
conda list
```
### install conda package
```
conda install <package_name>
```
### update conda package
```
conda update <package_name>
```
### remove conda package
```
conda remove <package_name>
```
## Channel Management with Conda
### list conda channels
```
conda config --show channels
```

# Jupyer Lab
### start Jupyter Lab
```
jupyter lab
```
### stop Jupyter Lab
```
jupyter lab stop
```
### install Jupyter Lab extension
```
jupyter labextension install <extension_name>
```
### list Jupyter Lab extensions
```
jupyter labextension list
```
### remove Jupyter Lab extension
```
jupyter labextension remove <extension_name>
```
### update Jupyter Lab extension

```
jupyter labextension update <extension_name>
```
### export Jupyter Lab configuration
```
jupyter lab config --export > jupyter_lab_config.py
```