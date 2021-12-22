# DBSClient version naming convention
Pypi only accepts version names with dots/"." separated numerical numbers. So DBSClient has a naming conversion that fulfils pypi requirement. We set the test versions as 0.n.m and production ones 4.x.y, where n, m, x and y may be any numerical numbers.

When a new tag formatted as 0.n.m created in github, CI/CD will automatically build a DBSClient package and upload it to test pypi. Because pypi repository does not reuse any versions were once in the repo, even the version was deleted from the repo. We suggest that do the all tests on test pypi. Once all tests pass, then create a production tag 4.x.y in github. This action will trigger a build and upload to pypi repo. 

```python
package_version = "3.17.0"
```

# Import needed package

You will need 2 libraries to build and install your package:
* build
* twine

To install them run the following commands:

```sh
python3 -m pip install --upgrade build
python3 -m pip install --upgrade twine
```

# Build

Now that everything is installed, you are able to build your package. To do so run the followings:

```sh
# to build tar ball of the current release
# 
# first make a proper tag, e.g. git tag 4.0.2
# then run the following command to create release tar-ball file
# it will be created under dist/dbs3-client-4.0.2.tar.gz
python3 setup.py sdist

# to install wheel package first ensure that you have wheel installed on your system
pip3 install wheel
