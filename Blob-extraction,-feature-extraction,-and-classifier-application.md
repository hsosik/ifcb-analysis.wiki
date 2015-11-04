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

## Blob extraction

Blob images (B&W masks specifying location of target in image) are computed and stored on disk. (Previously, blob images were computed during the feature extraction step and not saved.) The results are stored as png format images in zip files (one for each bin or roi file). Once the blob zip files exist, they can be accessed via web service for next steps in the processing or for manual inspection of the masks.

Start function where user must specify data access locations as input:
/ifcb-analysis/feature_extraction/blob_extraction/start_blob_batch_user_training.m

1. The function start_blob_batch_user_training.m takes three input variables: 1) string specifying local directory for raw data, 2) string specifying local directory to store the blob output, 3) false or true to optionally dis/enable parallel computing (default = false).
See example call by typing help at command line:
>> help start_blob_batch_user_training
2. Check out the relevant subdirectories from the SVN repository to make sure you have all the required m-files, then make sure the local subdirs (e.g., ../trunk/webservice_tools/, etc.) are saved in the MATLAB path.