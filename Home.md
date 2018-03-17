# IDEBench

## Installation
* Python 3.4 on Linux, Mac or Windows
* Numpy, SciPy and Pandas (only required when using the data/workflow generator)

## Running the Sample Driver
IDEBench comes with a sample driver. To test whether your environment is set up correctly, run the following command from IDEBench's root directory.

`python idebench.py --run-config runconfig_sample.json`

This will run the `mixed_0` workflow (see `data/flights/workflows`) using the sample driver (see `drivers/sample.py`). 
Upon completion you will find a detailed report in CSV format in the `reports` folder.
Note that the sample driver is merely a stub implementation of a IDEBench driver. It does not execute any queries.

## Running the MonetDB Driver
### Pre-requisites
* Install MonetDB on your system
* Install the Python Client API for MonetDB: `pip install pymonetdb`

### Setup
We recommend setting up MonetDB on your system as it serves a good baseline to compare other systems against, and can be used to compute the ground-truth for custom datasets and/or new workflows.
To run IDEBench on MonetDB, open `drivers/monetdb.py` and make sure the host, port and credentials to connect to monetdb are set correctly.