## Overview

This is a quick summary of current steps for IFCB image processing and classification for the case of data being accessed locally (i.e., not from IFCB Dashboard web services), and all processing and products being initiated manually via batch jobs run in MATLAB. 

The major steps are 

1. [blob extraction](#instructions-for-blob-extraction) 

2. [feature extraction](#instructions-for-feature-extraction)

3. [classifier application](#instructions-for-classifier-application) (presumes a classifier already exists).

These steps must be run in this order. 

Prior to following the instructions below, be sure to [get the code](./#how-to-get-the-code) and add all the local clone ifcb-analysis folders to your [MATLAB search path](http://www.mathworks.com/help/matlab/matlab_env/what-is-the-matlab-search-path.html). 

## Access to test data and products

Any IFCB data can be analyzed following these steps, but these instructions are initially posed for new users analyzing a local copy of the "user_training_test_data" that can be downloaded here:

[Test data](https://www.dropbox.com/s/raketv3gge8z7gr/user_training_test_data.zip?dl=0)

Example products and output are available here:

[Test data with products](https://www.dropbox.com/s/5u30o0ddam2ckhb/user_training_test_data_example_products.zip?dl=0)

NOTE: These links point to relatively large zip files (~1 GB).

## Instructions for blob extraction

Blob images (B&W masks specifying location of target in image) are computed and stored on disk. The results are stored as png format images in zip files (one for each bin or roi file). Once the blob zip files exist, they can be accessed via web service for next steps in the processing or for manual inspection of the masks.

Start function where user must specify data access locations as input:
/ifcb-analysis/feature_extraction/blob_extraction/start_blob_batch_user_training.m

The function **start_blob_batch_user_training** takes three input variables: 

1. string specifying local directory for raw data, 

2. string specifying local directory to store the blob output, 

3. false or true to optionally dis/enable parallel computing (default = false).

See example call by typing help at command line:

 &gt;&gt; **help start_blob_batch_user_training**

## Instructions for feature extraction

## Instructions for classifier application