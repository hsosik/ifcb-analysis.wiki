## **Summary:**

Running **startMC** allows you to:  
1) Edit the configuration file required for manual classification of ROI files from IFCB images  
2) Manually annotate images  
3) Save result files of all annotations

## **Advice to users:**  
Assume there will be more than one user of an IFCB data set or time series. Even if starting with one user, future collaborators, graduate students or technicians may also contribute to image annotation, or lead associated side projects. With this assumption, everyone in the user group should work from the same class list and the same result files stored in a common location. Combining result files from two users after the fact will be tricky. In addition, always back up manual result files! Other IFCB data products (e.g., blob images, feature files) can be reproduced with computing time, but manual result files represent many hours of work that cannot be automatically reproduced.

## **To run manual classify:**  
1. If you have not already cloned the ifcb-analysis code repository, installed MATLAB, and configured paths in MATLAB, follow the instructions [here](./wiki).  
1. Open MATLAB and type startMC on the command line.  

      > _Hint: This will launch the with most recent configuration (if one exists). You can type startMC(‘default’) to force start up with the default configuration. You can also force start up with a specific saved configuration by inserting the saved configuration file name: e.g., startMC(‘your_config_path and_filename_here’)._

![note1boring](https://cloud.githubusercontent.com/assets/14059636/19000397/50eb2baa-8710-11e6-94da-29f8babcab3b.png)
1. A small window will open with three buttons: Edit Configuration, Start Manual Classify, and Quit. Click on Edit Configuration.
![note2boring](https://cloud.githubusercontent.com/assets/14059636/19000434/93227fa0-8710-11e6-820d-78d066b796f9.png)