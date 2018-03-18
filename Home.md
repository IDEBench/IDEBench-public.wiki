# IDEBench

## Installation
* Python 3.4 on Linux, Mac or Windows
* Numpy, SciPy and Pandas (only required when using the data/workflow generator)
* MonetDB
* Python Client API for MonetDB: `pip install pymonetdb`

## Step 1: Generate a Dataset
To generate the default domestic flight dataset, run the following command:

`python datagen.py --sample-file data/flights/sample.csv --sample-descriptor data/flights/sample.json --size 500000000`

This will write 500M rows to a CSV file named `dataset.csv`.

## Step 2: Generate the Workload
To generate a workflow of a certain type and for a specific dataset, use the following command:

`python workflowgen.py --dataset flights --workflow-type independent.json --output myworkflow`

This will create a file named `data/flights/myworkflow.json` that contains 20 interactions (by default). The Workflow Generator uses a random seed, which can be manually set by using the `--seed` option (e.g., `--seed 42`), for instance to to create multiple workflows of the same type.
For other workflow types, see `data/flights/workflowtypes`.

## Step 3: Running the Sample Driver
IDEBench comes with a sample driver. To test whether your environment is set up correctly, run the following command from IDEBench's root directory.

`python idebench.py --run-config runconfig_sample.json`

This will run the `mixed_0` workflow (see `data/flights/workflows`) using the sample driver (see `drivers/sample.py`). 
Upon completion you will find a detailed report in CSV format in the `reports` folder.
Note that the sample driver is merely a stub implementation of a IDEBench driver. It does not execute any queries.

## Step 4: Setup MonetDB
We recommend setting up MonetDB on your system as it serves as a good baseline to compare to other systems, and can be easily used to compute the ground-truth for generated workflows.

1. Make sure MonetDB is installed on your system as well as the _pymonetdb_ package for Python.
2. Create a new database and import the data generated in Step 1 to your database (see [MonetDB Docs](https://www.monetdb.org/Documentation/Cookbooks/SQLrecipes/LoadingBulkData))
3. Open `drivers/monetdb.py` and make sure the host, port and credentials to connect to your local MonetDB installation are set correctly.

## Step 5: Compute Ground-truths
With MonetDB set up you can now compute the ground-truth for all workflows inside of a dataset. For instance, to compute the groundtruth for all workflows for the flight dataset run the following command:

`python idebench.py --settings-dataset flights --driver-name monetdb --groundtruth`

This will place the ground-truths for all workflows in the `data/flights/groundtruths` folder.