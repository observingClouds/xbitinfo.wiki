# xbitinfo

## About xbitinfo

Xbitinfo is an open-source Python package that enables lossy compression of geo-spatial data based on its information content. Embedded into the pangeo ecosystem, xbitinfo builds on top of xarray and dask and allows for fast compression and analysis of various data formats including netCDF and zarr. Xbitinfo addresses the challenge of increasingly large datasets that are currently created due to increasingly available compute power. Climate simulations with resolutions of sub-km scale with petabytes of output are just one example where xbitinfo can help to keep the dataset manageable.

## Getting started
A good general introduction about the compression technique that we use is presented in this [clip](https://www.youtube.com/watch?v=kcbOdwfskmY) and this [Nature paper](https://doi.org/10.1038/s43588-021-00156-2). This introduces the general concept of bit rounding and the original [Julia implementation](https://github.com/milankl/BitInformation.jl). An introductory movie about the python implementation can be found [here](https://doi.org/10.5281/zenodo.7259092)

## Contact
If you consider applying for the project ideas below, it's a good idea to contact @observingClouds before submitting the application to answer any questions you might have.

# Project ideas

Here is a list of projects we think are interesting and can be managed within the timeframe of the Google Summer of Code

1. Spatial varying compression intensities


See also [this discussion](https://github.com/observingClouds/xbitinfo/discussions/160)