
# Publishing python packages on pypi



## Requirements
### Install requirements
```
pip install setuptools wheel twine
```
### Set up pypi accounts
Sign up for an account at both pypi.org and test.pypi.org .


### Set up `.pypirc` settings file
Create a `~/.pypirc` file and fill in the user/pass, so that you don't have to type credentials everytime on upload.
```
[distutils]
index-servers =
    pypi
    testpypi

[pypi]
username: <username>
password: <password>

[testpypi]
repository: https://test.pypi.org/legacy/
username: <username>
password: <password>
```
See [docs](https://docs.python.org/3.6/distutils/packageindex.html#pypirc) for more on `.pypirc` setup instructions and format. 

## Quick steps

### Build distribution packages
In the directory containing `setup.py`:
```
python setup.py sdist bdist_wheel
```
### Upload to pypi test
```
twine upload --repository testpypi dist/*
```
### Test out install from pypi test
```
pip install --index-url https://test.pypi.org/simple/ --extra-index-url https://pypi.org/simple pkgname
```

### Upload to pypi
```
twine upload dist/*
```
 

## References
* https://packaging.python.org/tutorials/packaging-projects/
* https://docs.python.org/3.6/distutils/packageindex.html#pypirc