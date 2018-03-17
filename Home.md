# IDEBench

## Installation
* Python 3.4 on Linux, Mac or Windows
* Numpy and SciPy (only required when using the data/workflow generator)

## Running the Sample Driver
IDEBench comes with a sample driver. To test whether your environment is set up correctly, run the following command from IDEBench's root directory.

`python idebench.py --run-config runconfig_sample.json`

This will run the `mixed_0` workflow (see `data/flights/workflows`) using the sample driver (see `drivers/sample.py`). 
Upon completion you will find a detailed report in CSV format in the `reports` folder.