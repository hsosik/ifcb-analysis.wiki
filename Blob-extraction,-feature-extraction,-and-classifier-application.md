## Overview

This is a quick summary of current steps for IFCB image processing and classification for the case of data being accessed locally (i.e., not from IFCB Dashboard web services), and all processing and products being initiated manually via batch jobs run in MATLAB. 

The major steps are 

1. [blob extraction]() 

2. [feature extraction]()

3. [classifier application (presumes a classifier already exists)]().

These steps must be run in this order. 

## Access to test data and products

Any IFCB data can be analyzed following these steps, but these instructions are initially posed for new users analyzing a local copy of the "user_training_test_data" that can be downloaded here:

[Test data](https://www.dropbox.com/s/raketv3gge8z7gr/user_training_test_data.zip?dl=0)

Example products and output are available here:

[Test data with products](https://www.dropbox.com/s/5u30o0ddam2ckhb/user_training_test_data_example_products.zip?dl=0)

NOTE: These links point to relatively large zip files (~1 GB).
