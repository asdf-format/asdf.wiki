TODO: add more detail. For now this is intended to be a reminder of responsibilities related to `conda-forge`

* For every new release, update version and dependencies (if applicable) on `astroconda`: 
https://github.com/astroconda/astroconda-contrib/blob/master/asdf/meta.yaml

* For every new release, update version, dependencies, and checksum on `conda-forge`. The checksum is the `sha256` digest of the source distribution, which is available [here](https://pypi.org/project/asdf/#files). Builds here will be used to populate the the `astropy` conda channel:
https://github.com/conda-forge/asdf-feedstock/blob/master/recipe/meta.yaml