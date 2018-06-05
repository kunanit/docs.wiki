You could just install jupyter in each environment and launch jupyter server directly from the environment, but:
* You may have server customizations like nb-extensions or s3 storage that would be lost when creating a new jupyter environment
* You don't want to launch a new jupyter server for every environment
* You don't want to introduce large jupyter dependencies in the environment
* You don't want to have to set up port forwarding to access a jupyter server running inside a docker container

Desired result: run one jupyter server that can access multiple kernels, each corresponding to different conda environments or docker images.

![](https://lh6.googleusercontent.com/hc0gehPjJhzyYoaGyAXEv67WubP8XOyyx11902JADJ41PZjsQ365R0zyCqA0D9FVoa3Oq36iKmmF08sN81ojdZ92jwjNwKS_dElnj84tDjNjQVcYpSntuz1M5qb-LH8wqqRprznt)


## Setting up the Jupyter environment
If not already done, set up your conda environment for running the Jupyter server:
```
conda create -n jupyter-env
source activate jupyter-env
conda install jupyter
conda install -c conda-forge jupyterlab  # if you want jupyterlab
```


## Using conda environments as jupyter kernels

Install `nb_conda_kernels` in the server conda environment:
```
source activate jupyter-env
conda install -c conda-forge nb_conda_kernels
```

In each of the conda environments that you want to have available in the notebook server, install `ipykernel`

```
source activate my-conda-env
conda install ipykernel
```

Restart/refresh the browser if Jupyter is open, and your new kernel should be available to use.

### Doc references:
* https://anaconda.org/anaconda-nb-extensions/nb_conda_kernels

## Using Docker python environment as a kernel


### Install [docker_proxy_kernel]([https://github.com/andyneff/docker_proxy_kernel](https://github.com/andyneff/docker_proxy_kernel))

In the jupyter conda environment, install (from my modified github fork):

```
pip install git+https://github.com/kunanit/docker_proxy_kernel@install-package
```

### Install ipykernel in docker image
Add to python requirements file if applicable, or include 
```
RUN pip install ipykernel
```
in the Dockerfile
  
  
### Create a new kernel spec

In the [Jupyter kernel user location](http://jupyter-client.readthedocs.io/en/stable/kernels.html#kernel-specs) (e.g. `~/Library/Jupyter/kernels/` for Mac)
1.  Create a kernel directory (e.g. `mkdir ~/Library/Jupyter/kernels/{folder}`)
2.  Create kernel json file: `touch ~/Library/Jupyter/kernels/{folder}/kernel.json`
    

Template for `kernel.json`:
-  `{DISPLAYNAME}`: whatever the kernel name should display as in the drop-down
- `{IMAGE:TAG}`:  image and tag names of the docker image to use
```
{
    "display_name": "{DISPLAYNAME}",
    "argv": [
        "python", "-m", "docker_proxy_kernel",
        "-f", "{connection_file}",
        "--image", "{IMAGE:TAG}",
        "--cmd", "['python', '-m', 'ipykernel']"
	],
	"env": {},
	"language": "python"
}
```

Example:

 `~/Library/Jupyter/kernels/docker-icommons/kernel.json`:
```
{
    "display_name": "docker: icommons",
    "argv": [
        "python", "-m", "docker_proxy_kernel",
        "-f", "{connection_file}",
        "--image", "icommons:latest",
        "--cmd", "['python', '-m', 'ipykernel']"
    ],
    "env": {},
    "language": "python"
}
```

After adding the new kernel, you can check whether jupyter is able to detect it by running: `jupyter kernelspec list`

## Running django shell in docker kernel

If your docker image runs a django application, you can use the jupyter interface instead of a regular interactive python shell (via `python manage.py shell`) by using the docker image as a kernel.

As long as the working directory contains `manage.py`, the normal docker configuration and kernel spec can be used as shown above. At the beginning of the notebook, use the following to initialize the django environment:

```
import os
os.environ['DJANGO_SETTINGS_MODULE'] = 'your.settings.file'
import django
django.setup()
```
Now you can import django models, query the database, etc.

## Setting environment variables in docker kernel
Add environment variables to docker run command via docker-kernel-proxy args in kernel json:

Example:
```
{
 "display_name": "my kernel",
 "argv": [
      "python", "-m", "docker_proxy_kernel",
      "-f", "{connection_file}",
      "--image", "myimage:latest",
      "--cmd", "['python', '-m', 'ipykernel']",
      "--",
      "-e", "MY_VALUE=123",
      "-e", "MY_OTHER_VAR=abc"
 ],
 "env": {},
 "language": "python"
}

```

## Reference docs
* https://github.com/andyneff/docker_proxy_kernel
* https://github.com/clemsonciti/singularity-in-jupyter-notebook
* https://groups.google.com/forum/#!topic/jupyter/kQ9ZDX4rDEE
* https://nteract.gitbooks.io/hydrogen/docs/Usage/RemoteKernelConnection.html
