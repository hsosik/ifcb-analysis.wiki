# UNDER CONSTRUCTION

For IFCB image classification, we currently using a random forest algorithm (a supervised machine learning approach described by [Breiman](http://link.springer.com/article/10.1023%2FA%3A1010933404324)). Because this is a supervised approach, it requires a training set of example images for each class. The classifier is constructed on the basis of "features" or properties of the images (not the images themselves). Steps for prerequisite image processing and feature extraction are described [here](./Blob-extraction,-feature-extraction,-and-classifier-application#Overview). 

## Create a training set of annotated (labeled by class) IFCB images

Manual identification of images into desired classes can be done with the "Manual Classify" interface developed in the Sosik laboratory. A tutorial for its use will be forthcoming; in the meantime, please contact us for instructions to get started; send email to hsosik@whoi.edu. If you have cloned the whole ifcb-analysis repository, you can start using the interface. 

Start function for manual annotation of images:

/ifcb-analysis/manualclassify/startMC.m

This system produces output files that should be stored in a centralized, shared location for everyone contributing annotations for you data set. A useful convention is to save them in a folder named 'manual' located as a project or data set subfolder.

## Compile features for the training set

/ifcb-analysis/classification/compile_train_features_user_training.m

## Train (make) the classifier

/ifcb-analysis/classification/make_TreeBaggerClassifier_user_training.m

## Evaluate the classifier

/ifcb-analysis/classification/classifier_oob_analysis.m
