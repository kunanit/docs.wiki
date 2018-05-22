Some customizations I've found useful

## Conda environments as kernels
See my notes using `nb_conda_kernels` to use conda environments or docker images as jupyter kernels:

https://github.com/kunanit/docs/wiki/Jupyter-kernel-tricks


## Collapsible headings
Collapsible headings are a useful feature included in nb-extensions. This feature allows you to show/hide large sections of a large notebook with one click (instead of collapsing each cell individually).

See [https://github.com/ipython-contrib/jupyter_contrib_nbextensions](https://github.com/ipython-contrib/jupyter_contrib_nbextensions) for installation instructions.


## Modifying config

Some things that you might want to alter default config for:
-   Using s3 as notebook storage backend:
-   manually enabling `nb_conda_kernels` conda kernel search (only needed if you are using a config file to modify other configuration, and still want to use `nb_conda_kernels` functionality)
    ```
    c.NotebookApp.kernel_spec_manager_class = 'nb_conda_kernels.manager.CondaKernelSpecManager'
    ```


### Generating a new config file 

```
jupyter lab --generate-config
```
The new file gets created at `~/.jupyter/jupyter_notebook_config.py` by default.

You probably want to create a copy and rename the new config if you don’t want the default jupyter launch to use the new config. Now you can go and modify the new config file with your custom settings.

After making modifications, use the new configuration by specifying the config file as an argument when launching jupyter notebook or jupyter lab:
```
jupyter lab --config=~/.jupyter/new_config_file.py
```

### Use s3 as notebook storage backend

Modify the following values in the jupyter config file:

```
c.NotebookApp.contents_manager_class = 's3contents.S3ContentsManager'
c.S3ContentsManager.access_key_id = <access-key>
c.S3ContentsManager.secret_access_key = <secret-key>
c.S3ContentsManager.bucket = “<bucket-name>"
```
 
Access key id and secret access key settings can be left as None if aws config file already set up or IAM role set up on machine (i.e. long as boto3 can get credentials).

