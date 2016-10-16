v2 Feature File Content Description

# UNDER CONSTRUCTION - PLEASE BE PATIENT WHILE WE FINALIZE CONTENT AND WORK OUT FORMATTING ISSUES

|<sub> Fea v2 label |<sub> Description |<sub> Units |<sub> Add'l resources 
| --- | --- | --- | ---
|<sub> roi_number |<sub>Region of interest (ROI) number, consecutive from original data acquisition |<sub>NA	||
|<sub>Area	|<sub>cross-sectional area of largest contiguous blob in ROI	|<sub> squared pixels	|<sub> MATLAB regionprops function|
|<sub> Biovolume	|<sub> volume estimate for the largest blob, assuming cross-sections in the third dimension are locally circular (solid of revolution for simple shapes; distance map based for complex shapes)	|<sub> cubed pixels	|<sub> Moberg and Sosik 2012; doi: 10.4319/lom.2012.10.278|

|BoundingBox_xwidth	|dimension along the x-axis of the smallest rectangle containing the largest blob	|pixels	|MATLAB regionprops function|
|BoundingBox_ywidth	|dimension along the y-axis of the smallest rectangle containing the largest blob	|pixels	|MATLAB regionprops function|
|ConvexArea	|area of the smallest convex polygon that can contain the largest blob (area of the convex hull)	|squared pixels	|MATLAB regionprops function|
|ConvexPerimeter	|perimeter of the smallest convex polygon that can contain the largest blob	|pixels	|MATLAB regionprops function; computed from ConvexHull|
|Eccentricity	|eccentricity of the ellipse that has the same second-moments as the largest blob (0 = circle, 1 = line segment)	|dimensionless	|MATLAB regionprops function|
|EquivDiameter	|diameter of circle with same area as largest blob	|pixels	|MATLAB regionprops function|
|Extent	|area divided by the area of the bounding box	|pixels	|MATLAB regionprops function|
|FeretDiameter	|**INCORRECTLY computed in v2**; maximum distance between any two points along the boundary of the largest blob ("caliper diameter")	|pixels	|MATLAB regionprops function; computed from ConvexHull|
|H180	|Hausdorff distance (measure of how far two subsets of a space are from each other) between the largest blob and itself after rotation by 180 degrees along the major axis	|pixels	|HausdorffDist.m by Z. Danziger; MathWorks File Exchange; https://www.mathworks.com/matlabcentral/fileexchange/26738-hausdorff-distance/content/HausdorffDist.m|
|H90	|Hausdorff distance (measure of how far two subsets of a space are from each other) between the largest blob and itself after rotation by 90 degrees along the major axis	|pixels	|HausdorffDist.m by Z. Danziger; MathWorks File Exchange; https://www.mathworks.com/matlabcentral/fileexchange/26738-hausdorff-distance/content/HausdorffDist.m|
|Hflip	|Hausdorff distance (measure of how far two subsets of a space are from each other) between the largest blob and itself after reflection across the major axis	|pixels	|HausdorffDist.m by Z. Danziger; MathWorks File Exchange; https://www.mathworks.com/matlabcentral/fileexchange/26738-hausdorff-distance/content/HausdorffDist.m|
|MajorAxisLength	|length of the major axis of the ellipse that has the same normalized second central moment as the region	|pixels	|MATLAB regionprops function|
|MinorAxisLength	|length of the minor axis of the ellipse that has the same normalized second central moment as the region	|pixels	|MATLAB regionprops function|
|Orientation	|angle between the x-axis and the major axis of the ellipse that has the same second-moments as the blob	|degrees	|MATLAB regionprops function|
|Perimeter	|distance around the boundary of the largest blob	|pixels	|MATLAB regionprops function|
|RWcenter2total_powerratio	|	|	||
|RWhalfpowerintegral	|	|	||
|Solidity	|proportion of the pixels in its convex hull that are also in the largest blob (Area/ConvexArea)	|dimensionless	|MATLAB regionprops function|
|moment_invariant1	|first moment invariant (invariant to scale, translation, and rotation) for shape indication	|	|DIPUM function invmoments; http://www.imageprocessingplace.com/|
|moment_invariant2	|second moment invariant (invariant to scale, translation, and rotation) for shape indication, computed for the largest blob	|	|DIPUM function invmoments; D27http://www.imageprocessingplace.com/D70|
|moment_invariant3	|third moment invariant (invariant to scale, translation, and rotation) for shape indication, computed for the largest blob	|	|DIPUM function invmoments; http://www.imageprocessingplace.com/|
|moment_invariant4	|fourth moment invariant (invariant to scale, translation, and rotation) for shape indication, computed for the largest blob	|	|DIPUM function invmoments; http://www.imageprocessingplace.com/|
|moment_invariant5	|fifth moment invariant (invariant to scale, translation, and rotation) for shape indication, computed for the largest blob	|	|DIPUM function invmoments; http://www.imageprocessingplace.com/|
|moment_invariant6	|sixth moment invariant (invariant to scale, translation, and rotation) for shape indication, computed for the largest blob	|	|DIPUM function invmoments; http://www.imageprocessingplace.com/|
|moment_invariant7	|seventh moment invariant (invariant to scale, translation, and rotation) for shape indication, , computed for the largest blob	|	|DIPUM function invmoments; http://www.imageprocessingplace.com/|
|numBlobs	|number of separate connected blobs in ROI	|NA	||
|shapehist_kurtosis_normEqD	|	|	||
|shapehist_mean_normEqD	|	|	||
|shapehist_median_normEqD	|	|	||
|shapehist_mode_normEqD	|	|	||
|shapehist_skewness_normEqD	|	|	||
|summedArea	|Area summed for all blobs	|squared pixels	|MATLAB regionprops function|
|summedBiovolume	|Biovolume summed for all blobs	|cubed pixels	|MATLAB regionprops function|
|summedConvexArea	|ConvexArea summed for all blobs	|squared pixels	|MATLAB regionprops function|
|summedConvexPerimeter	|ConvexPerimeter summed for all blobs	|pixels	|MATLAB regionprops function|
|summedFeretDiameter	|**INCORRECTLY computed in v2**; FeretDiameter summed for all+ blobs	|pixels	|MATLAB regionprops function; computed from ConvexHull|
|summedMajorAxisLength	|MajorAxisLength summed for all blobs	|pixels	|MATLAB regionprops function|
|summedMinorAxisLength	|MinorAxisLength summed for all blobs	|pixels	|MATLAB regionprops function|
|summedPerimeter	|Perimeter summed for all blobs	|pixels	|MATLAB regionprops function|
|texture_average_contrast	|Average contrast of pixel gray levels inside blob after brightness adjustment so that 1% of pixels are saturated high and low	|	|MATLAB imadjust function; DIPUM statxture function, http://www.imageprocessingplace.com/|
|texture_average_gray_level	|Average gray level of pixels inside blob after brightness adjustment so that 1% of pixels are saturated high and low	|NA	|MATLAB imadjust function; DIPUM statxture function, http://www.imageprocessingplace.com/|
|texture_entropy	|Entropy (measure of randomness) of pixel gray levels inside blob after brightness adjustment so that 1% of pixels are saturated high and low	|	|MATLAB imadjust function; DIPUM statxture function, http://www.imageprocessingplace.com/|
|texture_smoothness	|Smoothness measure of pixel gray levels inside blob after brightness adjustment so that 1% of pixels are saturated high and low	|	|MATLAB imadjust function; DIPUM statxture function, http://www.imageprocessingplace.com/|
|texture_third_moment	|Normalized third moment pixel gray levels inside blob after brightness adjustment so that 1% of pixels are saturated high and low	|	|MATLAB imadjust function; DIPUM statxture function, http://www.imageprocessingplace.com/|
|texture_uniformity	|Uniformity measure of pixel gray levels inside blob after brightness adjustment so that 1% of pixels are saturated high and low	|	|MATLAB imadjust function; DIPUM statxture function, http://www.imageprocessingplace.com/|
|RotatedArea	|Area of largest blob after rotation to align major axis along x-axis	|squared pixels	|MATLAB regionprops function|
|RotatedBoundingBox_xwidth	|dimension along the x-axis of the smallest rectangle containing the largest blob after rotation to align major axis along x-axis	|pixels	|MATLAB regionprops function|
|RotatedBoundingBox_ywidth	|dimension along the y-axis of the smallest rectangle containing the largest blob after rotation to align major axis along x-axis	|pixels	|MATLAB regionprops function|
|Wedge01	|relative power in sequential radial wedge in frequency space (2-D FFT) for blob image	|dimensionless	||
|Wedge02	|relative power in sequential radial wedge in frequency space (2-D FFT) for blob image	|dimensionless	||
|Wedge03	|relative power in sequential radial wedge in frequency space (2-D FFT) for blob image	|dimensionless	||
|Wedge04	|relative power in sequential radial wedge in frequency space (2-D FFT) for blob image	|dimensionless	||
|Wedge05	|relative power in sequential radial wedge in frequency space (2-D FFT) for blob image	|dimensionless	||
|Wedge06	|relative power in sequential radial wedge in frequency space (2-D FFT) for blob image	|dimensionless	||
|Wedge07	|relative power in sequential radial wedge in frequency space (2-D FFT) for blob image	|dimensionless	||
|Wedge08	|relative power in sequential radial wedge in frequency space (2-D FFT) for blob image	|dimensionless	||
|Wedge09	|relative power in sequential radial wedge in frequency space (2-D FFT) for blob image	|dimensionless	||
|Wedge10	|relative power in sequential radial wedge in frequency space (2-D FFT) for blob image	|dimensionless	||
|Wedge11	|relative power in sequential radial wedge in frequency space (2-D FFT) for blob image	|dimensionless	||
|Wedge12	|relative power in sequential radial wedge in frequency space (2-D FFT) for blob image	|dimensionless	||
|Wedge13	|relative power in sequential radial wedge in frequency space (2-D FFT) for blob image	|dimensionless	||
|Wedge14	|relative power in sequential radial wedge in frequency space (2-D FFT) for blob image	|dimensionless	||
|Wedge15	|relative power in sequential radial wedge in frequency space (2-D FFT) for blob image	|dimensionless	||
|Wedge16	|relative power in sequential radial wedge in frequency space (2-D FFT) for blob image	|dimensionless	||
|Wedge17	|relative power in sequential radial wedge in frequency space (2-D FFT) for blob image	|dimensionless	||
|Wedge18	|relative power in sequential radial wedge in frequency space (2-D FFT) for blob image	|dimensionless	||
|Wedge19	|relative power in sequential radial wedge in frequency space (2-D FFT) for blob image	|dimensionless	||
|Wedge20	|relative power in sequential radial wedge in frequency space (2-D FFT) for blob image	|dimensionless	||
|Wedge21	|relative power in sequential radial wedge in frequency space (2-D FFT) for blob image	|dimensionless	||
|Wedge22	|relative power in sequential radial wedge in frequency space (2-D FFT) for blob image	|dimensionless	||
|Wedge23	|relative power in sequential radial wedge in frequency space (2-D FFT) for blob image	|dimensionless	||
|Wedge24	|relative power in sequential radial wedge in frequency space (2-D FFT) for blob image	|dimensionless	||
|Wedge25	|relative power in sequential radial wedge in frequency space (2-D FFT) for blob image	|dimensionless	||
|Wedge26	|relative power in sequential radial wedge in frequency space (2-D FFT) for blob image	|dimensionless	||
|Wedge27	|relative power in sequential radial wedge in frequency space (2-D FFT) for blob image	|dimensionless	||
|Wedge28	|relative power in sequential radial wedge in frequency space (2-D FFT) for blob image	|dimensionless	||
|Wedge29	|relative power in sequential radial wedge in frequency space (2-D FFT) for blob image	|dimensionless	||
|Wedge30	|relative power in sequential radial wedge in frequency space (2-D FFT) for blob image	|dimensionless	||
|Wedge31	|relative power in sequential radial wedge in frequency space (2-D FFT) for blob image	|dimensionless	||
|Wedge32	|relative power in sequential radial wedge in frequency space (2-D FFT) for blob image	|dimensionless	||
|Wedge33	|relative power in sequential radial wedge in frequency space (2-D FFT) for blob image	|dimensionless	||
|Wedge34	|relative power in sequential radial wedge in frequency space (2-D FFT) for blob image	|dimensionless	||
|Wedge35	|relative power in sequential radial wedge in frequency space (2-D FFT) for blob image	|dimensionless	||
|Wedge36	|relative power in sequential radial wedge in frequency space (2-D FFT) for blob image	|dimensionless	||
|Wedge37	|relative power in sequential radial wedge in frequency space (2-D FFT) for blob image	|dimensionless	||
|Wedge38	|relative power in sequential radial wedge in frequency space (2-D FFT) for blob image	|dimensionless	||
|Wedge39	|relative power in sequential radial wedge in frequency space (2-D FFT) for blob image	|dimensionless	||
|Wedge40	|relative power in sequential radial wedge in frequency space (2-D FFT) for blob image	|dimensionless	||
|Wedge41	|relative power in sequential radial wedge in frequency space (2-D FFT) for blob image	|dimensionless	||
|Wedge42	|relative power in sequential radial wedge in frequency space (2-D FFT) for blob image	|dimensionless	||
|Wedge43	|relative power in sequential radial wedge in frequency space (2-D FFT) for blob image	|dimensionless	||
|Wedge44	|relative power in sequential radial wedge in frequency space (2-D FFT) for blob image	|dimensionless	||
|Wedge45	|relative power in sequential radial wedge in frequency space (2-D FFT) for blob image	|dimensionless	||
|Wedge46	|relative power in sequential radial wedge in frequency space (2-D FFT) for blob image	|dimensionless	||
|Wedge47	|relative power in sequential radial wedge in frequency space (2-D FFT) for blob image	|dimensionless	||
|Wedge48	|relative power in sequential radial wedge in frequency space (2-D FFT) for blob image	|dimensionless	||
|Ring01	|relative power in sequential concentric ring in frequency space (2-D FFT) for blob image	|dimensionless	||
|Ring02	|relative power in sequential concentric ring in frequency space (2-D FFT) for blob image	|dimensionless	||
|Ring03	|relative power in sequential concentric ring in frequency space (2-D FFT) for blob image	|dimensionless	||
|Ring04	|relative power in sequential concentric ring in frequency space (2-D FFT) for blob image	|dimensionless	||
|Ring05	|relative power in sequential concentric ring in frequency space (2-D FFT) for blob image	|dimensionless	||
|Ring06	|relative power in sequential concentric ring in frequency space (2-D FFT) for blob image	|dimensionless	||
|Ring07	|relative power in sequential concentric ring in frequency space (2-D FFT) for blob image	|dimensionless	||
|Ring08	|relative power in sequential concentric ring in frequency space (2-D FFT) for blob image	|dimensionless	||
|Ring09	|relative power in sequential concentric ring in frequency space (2-D FFT) for blob image	|dimensionless	||
|Ring10	|relative power in sequential concentric ring in frequency space (2-D FFT) for blob image	|dimensionless	||
|Ring11	|relative power in sequential concentric ring in frequency space (2-D FFT) for blob image	|dimensionless	||
|Ring12	|relative power in sequential concentric ring in frequency space (2-D FFT) for blob image	|dimensionless	||
|Ring13	|relative power in sequential concentric ring in frequency space (2-D FFT) for blob image	|dimensionless	||
|Ring14	|relative power in sequential concentric ring in frequency space (2-D FFT) for blob image	|dimensionless	||
|Ring15	|relative power in sequential concentric ring in frequency space (2-D FFT) for blob image	|dimensionless	||
|Ring16	|relative power in sequential concentric ring in frequency space (2-D FFT) for blob image	|dimensionless	||
|Ring17	|relative power in sequential concentric ring in frequency space (2-D FFT) for blob image	|dimensionless	||
|Ring18	|relative power in sequential concentric ring in frequency space (2-D FFT) for blob image	|dimensionless	||
|Ring19	|relative power in sequential concentric ring in frequency space (2-D FFT) for blob image	|dimensionless	||
|Ring20	|relative power in sequential concentric ring in frequency space (2-D FFT) for blob image	|dimensionless	||
|Ring21	|relative power in sequential concentric ring in frequency space (2-D FFT) for blob image	|dimensionless	||
|Ring22	|relative power in sequential concentric ring in frequency space (2-D FFT) for blob image	|dimensionless	||
|Ring23	|relative power in sequential concentric ring in frequency space (2-D FFT) for blob image	|dimensionless	||
|Ring24	|relative power in sequential concentric ring in frequency space (2-D FFT) for blob image	|dimensionless	||
|Ring25	|relative power in sequential concentric ring in frequency space (2-D FFT) for blob image	|dimensionless	||
|Ring26	|relative power in sequential concentric ring in frequency space (2-D FFT) for blob image	|dimensionless	||
|Ring27	|relative power in sequential concentric ring in frequency space (2-D FFT) for blob image	|dimensionless	||
|Ring28	|relative power in sequential concentric ring in frequency space (2-D FFT) for blob image	|dimensionless	||
|Ring29	|relative power in sequential concentric ring in frequency space (2-D FFT) for blob image	|dimensionless	||
|Ring30	|relative power in sequential concentric ring in frequency space (2-D FFT) for blob image	|dimensionless	||
|Ring31	|relative power in sequential concentric ring in frequency space (2-D FFT) for blob image	|dimensionless	||
|Ring32	|relative power in sequential concentric ring in frequency space (2-D FFT) for blob image	|dimensionless	||
|Ring33	|relative power in sequential concentric ring in frequency space (2-D FFT) for blob image	|dimensionless	||
|Ring34	|relative power in sequential concentric ring in frequency space (2-D FFT) for blob image	|dimensionless	||
|Ring35	|relative power in sequential concentric ring in frequency space (2-D FFT) for blob image	|dimensionless	||
|Ring36	|relative power in sequential concentric ring in frequency space (2-D FFT) for blob image	|dimensionless	||
|Ring37	|relative power in sequential concentric ring in frequency space (2-D FFT) for blob image	|dimensionless	||
|Ring38	|relative power in sequential concentric ring in frequency space (2-D FFT) for blob image	|dimensionless	||
|Ring39	|relative power in sequential concentric ring in frequency space (2-D FFT) for blob image	|dimensionless	||
|Ring40	|relative power in sequential concentric ring in frequency space (2-D FFT) for blob image	|dimensionless	||
|Ring41	|relative power in sequential concentric ring in frequency space (2-D FFT) for blob image	|dimensionless	||
|Ring42	|relative power in sequential concentric ring in frequency space (2-D FFT) for blob image	|dimensionless	||
|Ring43	|relative power in sequential concentric ring in frequency space (2-D FFT) for blob image	|dimensionless	||
|Ring44	|relative power in sequential concentric ring in frequency space (2-D FFT) for blob image	|dimensionless	||
|Ring45	|relative power in sequential concentric ring in frequency space (2-D FFT) for blob image	|dimensionless	||
|Ring46	|relative power in sequential concentric ring in frequency space (2-D FFT) for blob image	|dimensionless	||
|Ring47	|relative power in sequential concentric ring in frequency space (2-D FFT) for blob image	|dimensionless	||
|Ring48	|relative power in sequential concentric ring in frequency space (2-D FFT) for blob image	|dimensionless	||
|Ring49	|relative power in sequential concentric ring in frequency space (2-D FFT) for blob image	|dimensionless	||
|Ring50	|relative power in sequential concentric ring in frequency space (2-D FFT) for blob image	|dimensionless	||
|HOG01	|sequential element of Histogram of Oriented Gradients (shape feature descriptors) for ROI	|	|HOG.m by O. Ludwig; MathWorks File Exchange; https://www.mathworks.com/matlabcentral/fileexchange/28689-hog-descriptor-for-matlab/content/HOG.m|
|HOG02	|sequential element of Histogram of Oriented Gradients (shape feature descriptors) for ROI	|	|HOG.m by O. Ludwig; MathWorks File Exchange; https://www.mathworks.com/matlabcentral/fileexchange/28689-hog-descriptor-for-matlab/content/HOG.m|
|HOG03	|sequential element of Histogram of Oriented Gradients (shape feature descriptors) for ROI	|	|HOG.m by O. Ludwig; MathWorks File Exchange; https://www.mathworks.com/matlabcentral/fileexchange/28689-hog-descriptor-for-matlab/content/HOG.m|
|HOG04	|sequential element of Histogram of Oriented Gradients (shape feature descriptors) for ROI	|	|HOG.m by O. Ludwig; MathWorks File Exchange; https://www.mathworks.com/matlabcentral/fileexchange/28689-hog-descriptor-for-matlab/content/HOG.m|
|HOG05	|sequential element of Histogram of Oriented Gradients (shape feature descriptors) for ROI	|	|HOG.m by O. Ludwig; MathWorks File Exchange; https://www.mathworks.com/matlabcentral/fileexchange/28689-hog-descriptor-for-matlab/content/HOG.m|
|HOG06	|sequential element of Histogram of Oriented Gradients (shape feature descriptors) for ROI	|	|HOG.m by O. Ludwig; MathWorks File Exchange; https://www.mathworks.com/matlabcentral/fileexchange/28689-hog-descriptor-for-matlab/content/HOG.m|
|HOG07	|sequential element of Histogram of Oriented Gradients (shape feature descriptors) for ROI	|	|HOG.m by O. Ludwig; MathWorks File Exchange; https://www.mathworks.com/matlabcentral/fileexchange/28689-hog-descriptor-for-matlab/content/HOG.m|
|HOG08	|sequential element of Histogram of Oriented Gradients (shape feature descriptors) for ROI	|	|HOG.m by O. Ludwig; MathWorks File Exchange; https://www.mathworks.com/matlabcentral/fileexchange/28689-hog-descriptor-for-matlab/content/HOG.m|
|HOG09	|sequential element of Histogram of Oriented Gradients (shape feature descriptors) for ROI	|	|HOG.m by O. Ludwig; MathWorks File Exchange; https://www.mathworks.com/matlabcentral/fileexchange/28689-hog-descriptor-for-matlab/content/HOG.m|
|HOG10	|sequential element of Histogram of Oriented Gradients (shape feature descriptors) for ROI	|	|HOG.m by O. Ludwig; MathWorks File Exchange; https://www.mathworks.com/matlabcentral/fileexchange/28689-hog-descriptor-for-matlab/content/HOG.m|
|HOG11	|sequential element of Histogram of Oriented Gradients (shape feature descriptors) for ROI	|	|HOG.m by O. Ludwig; MathWorks File Exchange; https://www.mathworks.com/matlabcentral/fileexchange/28689-hog-descriptor-for-matlab/content/HOG.m|
|HOG12	|sequential element of Histogram of Oriented Gradients (shape feature descriptors) for ROI	|	|HOG.m by O. Ludwig; MathWorks File Exchange; https://www.mathworks.com/matlabcentral/fileexchange/28689-hog-descriptor-for-matlab/content/HOG.m|
|HOG13	|sequential element of Histogram of Oriented Gradients (shape feature descriptors) for ROI	|	|HOG.m by O. Ludwig; MathWorks File Exchange; https://www.mathworks.com/matlabcentral/fileexchange/28689-hog-descriptor-for-matlab/content/HOG.m|
|HOG14	|sequential element of Histogram of Oriented Gradients (shape feature descriptors) for ROI	|	|HOG.m by O. Ludwig; MathWorks File Exchange; https://www.mathworks.com/matlabcentral/fileexchange/28689-hog-descriptor-for-matlab/content/HOG.m|
|HOG15	|sequential element of Histogram of Oriented Gradients (shape feature descriptors) for ROI	|	|HOG.m by O. Ludwig; MathWorks File Exchange; https://www.mathworks.com/matlabcentral/fileexchange/28689-hog-descriptor-for-matlab/content/HOG.m|
|HOG16	|sequential element of Histogram of Oriented Gradients (shape feature descriptors) for ROI	|	|HOG.m by O. Ludwig; MathWorks File Exchange; https://www.mathworks.com/matlabcentral/fileexchange/28689-hog-descriptor-for-matlab/content/HOG.m|
|HOG17	|sequential element of Histogram of Oriented Gradients (shape feature descriptors) for ROI	|	|HOG.m by O. Ludwig; MathWorks File Exchange; https://www.mathworks.com/matlabcentral/fileexchange/28689-hog-descriptor-for-matlab/content/HOG.m|
|HOG18	|sequential element of Histogram of Oriented Gradients (shape feature descriptors) for ROI	|	|HOG.m by O. Ludwig; MathWorks File Exchange; https://www.mathworks.com/matlabcentral/fileexchange/28689-hog-descriptor-for-matlab/content/HOG.m|
|HOG19	|sequential element of Histogram of Oriented Gradients (shape feature descriptors) for ROI	|	|HOG.m by O. Ludwig; MathWorks File Exchange; https://www.mathworks.com/matlabcentral/fileexchange/28689-hog-descriptor-for-matlab/content/HOG.m|
|HOG20	|sequential element of Histogram of Oriented Gradients (shape feature descriptors) for ROI	|	|HOG.m by O. Ludwig; MathWorks File Exchange; https://www.mathworks.com/matlabcentral/fileexchange/28689-hog-descriptor-for-matlab/content/HOG.m|
|HOG21	|sequential element of Histogram of Oriented Gradients (shape feature descriptors) for ROI	|	|HOG.m by O. Ludwig; MathWorks File Exchange; https://www.mathworks.com/matlabcentral/fileexchange/28689-hog-descriptor-for-matlab/content/HOG.m|
|HOG22	|sequential element of Histogram of Oriented Gradients (shape feature descriptors) for ROI	|	|HOG.m by O. Ludwig; MathWorks File Exchange; https://www.mathworks.com/matlabcentral/fileexchange/28689-hog-descriptor-for-matlab/content/HOG.m|
|HOG23	|sequential element of Histogram of Oriented Gradients (shape feature descriptors) for ROI	|	|HOG.m by O. Ludwig; MathWorks File Exchange; https://www.mathworks.com/matlabcentral/fileexchange/28689-hog-descriptor-for-matlab/content/HOG.m|
|HOG24	|sequential element of Histogram of Oriented Gradients (shape feature descriptors) for ROI	|	|HOG.m by O. Ludwig; MathWorks File Exchange; https://www.mathworks.com/matlabcentral/fileexchange/28689-hog-descriptor-for-matlab/content/HOG.m|
|HOG25	|sequential element of Histogram of Oriented Gradients (shape feature descriptors) for ROI	|	|HOG.m by O. Ludwig; MathWorks File Exchange; https://www.mathworks.com/matlabcentral/fileexchange/28689-hog-descriptor-for-matlab/content/HOG.m|
|HOG26	|sequential element of Histogram of Oriented Gradients (shape feature descriptors) for ROI	|	|HOG.m by O. Ludwig; MathWorks File Exchange; https://www.mathworks.com/matlabcentral/fileexchange/28689-hog-descriptor-for-matlab/content/HOG.m|
|HOG27	|sequential element of Histogram of Oriented Gradients (shape feature descriptors) for ROI	|	|HOG.m by O. Ludwig; MathWorks File Exchange; https://www.mathworks.com/matlabcentral/fileexchange/28689-hog-descriptor-for-matlab/content/HOG.m|
|HOG28	|sequential element of Histogram of Oriented Gradients (shape feature descriptors) for ROI	|	|HOG.m by O. Ludwig; MathWorks File Exchange; https://www.mathworks.com/matlabcentral/fileexchange/28689-hog-descriptor-for-matlab/content/HOG.m|
|HOG29	|sequential element of Histogram of Oriented Gradients (shape feature descriptors) for ROI	|	|HOG.m by O. Ludwig; MathWorks File Exchange; https://www.mathworks.com/matlabcentral/fileexchange/28689-hog-descriptor-for-matlab/content/HOG.m|
|HOG30	|sequential element of Histogram of Oriented Gradients (shape feature descriptors) for ROI	|	|HOG.m by O. Ludwig; MathWorks File Exchange; https://www.mathworks.com/matlabcentral/fileexchange/28689-hog-descriptor-for-matlab/content/HOG.m|
|HOG31	|sequential element of Histogram of Oriented Gradients (shape feature descriptors) for ROI	|	|HOG.m by O. Ludwig; MathWorks File Exchange; https://www.mathworks.com/matlabcentral/fileexchange/28689-hog-descriptor-for-matlab/content/HOG.m|
|HOG32	|sequential element of Histogram of Oriented Gradients (shape feature descriptors) for ROI	|	|HOG.m by O. Ludwig; MathWorks File Exchange; https://www.mathworks.com/matlabcentral/fileexchange/28689-hog-descriptor-for-matlab/content/HOG.m|
|HOG33	|sequential element of Histogram of Oriented Gradients (shape feature descriptors) for ROI	|	|HOG.m by O. Ludwig; MathWorks File Exchange; https://www.mathworks.com/matlabcentral/fileexchange/28689-hog-descriptor-for-matlab/content/HOG.m|
|HOG34	|sequential element of Histogram of Oriented Gradients (shape feature descriptors) for ROI	|	|HOG.m by O. Ludwig; MathWorks File Exchange; https://www.mathworks.com/matlabcentral/fileexchange/28689-hog-descriptor-for-matlab/content/HOG.m|
|HOG35	|sequential element of Histogram of Oriented Gradients (shape feature descriptors) for ROI	|	|HOG.m by O. Ludwig; MathWorks File Exchange; https://www.mathworks.com/matlabcentral/fileexchange/28689-hog-descriptor-for-matlab/content/HOG.m|
|HOG36	|sequential element of Histogram of Oriented Gradients (shape feature descriptors) for ROI	|	|HOG.m by O. Ludwig; MathWorks File Exchange; https://www.mathworks.com/matlabcentral/fileexchange/28689-hog-descriptor-for-matlab/content/HOG.m|
|HOG37	|sequential element of Histogram of Oriented Gradients (shape feature descriptors) for ROI	|	|HOG.m by O. Ludwig; MathWorks File Exchange; https://www.mathworks.com/matlabcentral/fileexchange/28689-hog-descriptor-for-matlab/content/HOG.m|
|HOG38	|sequential element of Histogram of Oriented Gradients (shape feature descriptors) for ROI	|	|HOG.m by O. Ludwig; MathWorks File Exchange; https://www.mathworks.com/matlabcentral/fileexchange/28689-hog-descriptor-for-matlab/content/HOG.m|
|HOG39	|sequential element of Histogram of Oriented Gradients (shape feature descriptors) for ROI	|	|HOG.m by O. Ludwig; MathWorks File Exchange; https://www.mathworks.com/matlabcentral/fileexchange/28689-hog-descriptor-for-matlab/content/HOG.m|
|HOG40	|sequential element of Histogram of Oriented Gradients (shape feature descriptors) for ROI	|	|HOG.m by O. Ludwig; MathWorks File Exchange; https://www.mathworks.com/matlabcentral/fileexchange/28689-hog-descriptor-for-matlab/content/HOG.m|
|HOG41	|sequential element of Histogram of Oriented Gradients (shape feature descriptors) for ROI	|	|HOG.m by O. Ludwig; MathWorks File Exchange; https://www.mathworks.com/matlabcentral/fileexchange/28689-hog-descriptor-for-matlab/content/HOG.m|
|HOG42	|sequential element of Histogram of Oriented Gradients (shape feature descriptors) for ROI	|	|HOG.m by O. Ludwig; MathWorks File Exchange; https://www.mathworks.com/matlabcentral/fileexchange/28689-hog-descriptor-for-matlab/content/HOG.m|
|HOG43	|sequential element of Histogram of Oriented Gradients (shape feature descriptors) for ROI	|	|HOG.m by O. Ludwig; MathWorks File Exchange; https://www.mathworks.com/matlabcentral/fileexchange/28689-hog-descriptor-for-matlab/content/HOG.m|
|HOG44	|sequential element of Histogram of Oriented Gradients (shape feature descriptors) for ROI	|	|HOG.m by O. Ludwig; MathWorks File Exchange; https://www.mathworks.com/matlabcentral/fileexchange/28689-hog-descriptor-for-matlab/content/HOG.m|
|HOG45	|sequential element of Histogram of Oriented Gradients (shape feature descriptors) for ROI	|	|HOG.m by O. Ludwig; MathWorks File Exchange; https://www.mathworks.com/matlabcentral/fileexchange/28689-hog-descriptor-for-matlab/content/HOG.m|
|HOG46	|sequential element of Histogram of Oriented Gradients (shape feature descriptors) for ROI	|	|HOG.m by O. Ludwig; MathWorks File Exchange; https://www.mathworks.com/matlabcentral/fileexchange/28689-hog-descriptor-for-matlab/content/HOG.m|
|HOG47	|sequential element of Histogram of Oriented Gradients (shape feature descriptors) for ROI	|	|HOG.m by O. Ludwig; MathWorks File Exchange; https://www.mathworks.com/matlabcentral/fileexchange/28689-hog-descriptor-for-matlab/content/HOG.m|
|HOG48	|sequential element of Histogram of Oriented Gradients (shape feature descriptors) for ROI	|	|HOG.m by O. Ludwig; MathWorks File Exchange; https://www.mathworks.com/matlabcentral/fileexchange/28689-hog-descriptor-for-matlab/content/HOG.m|
|HOG49	|sequential element of Histogram of Oriented Gradients (shape feature descriptors) for ROI	|	|HOG.m by O. Ludwig; MathWorks File Exchange; https://www.mathworks.com/matlabcentral/fileexchange/28689-hog-descriptor-for-matlab/content/HOG.m|
|HOG50	|sequential element of Histogram of Oriented Gradients (shape feature descriptors) for ROI	|	|HOG.m by O. Ludwig; MathWorks File Exchange; https://www.mathworks.com/matlabcentral/fileexchange/28689-hog-descriptor-for-matlab/content/HOG.m|
|HOG51	|sequential element of Histogram of Oriented Gradients (shape feature descriptors) for ROI	|	|HOG.m by O. Ludwig; MathWorks File Exchange; https://www.mathworks.com/matlabcentral/fileexchange/28689-hog-descriptor-for-matlab/content/HOG.m|
|HOG52	|sequential element of Histogram of Oriented Gradients (shape feature descriptors) for ROI	|	|HOG.m by O. Ludwig; MathWorks File Exchange; https://www.mathworks.com/matlabcentral/fileexchange/28689-hog-descriptor-for-matlab/content/HOG.m|
|HOG53	|sequential element of Histogram of Oriented Gradients (shape feature descriptors) for ROI	|	|HOG.m by O. Ludwig; MathWorks File Exchange; https://www.mathworks.com/matlabcentral/fileexchange/28689-hog-descriptor-for-matlab/content/HOG.m|
|HOG54	|sequential element of Histogram of Oriented Gradients (shape feature descriptors) for ROI	|	|HOG.m by O. Ludwig; MathWorks File Exchange; https://www.mathworks.com/matlabcentral/fileexchange/28689-hog-descriptor-for-matlab/content/HOG.m|
|HOG55	|sequential element of Histogram of Oriented Gradients (shape feature descriptors) for ROI	|	|HOG.m by O. Ludwig; MathWorks File Exchange; https://www.mathworks.com/matlabcentral/fileexchange/28689-hog-descriptor-for-matlab/content/HOG.m|
|HOG56	|sequential element of Histogram of Oriented Gradients (shape feature descriptors) for ROI	|	|HOG.m by O. Ludwig; MathWorks File Exchange; https://www.mathworks.com/matlabcentral/fileexchange/28689-hog-descriptor-for-matlab/content/HOG.m|
|HOG57	|sequential element of Histogram of Oriented Gradients (shape feature descriptors) for ROI	|	|HOG.m by O. Ludwig; MathWorks File Exchange; https://www.mathworks.com/matlabcentral/fileexchange/28689-hog-descriptor-for-matlab/content/HOG.m|
|HOG58	|sequential element of Histogram of Oriented Gradients (shape feature descriptors) for ROI	|	|HOG.m by O. Ludwig; MathWorks File Exchange; https://www.mathworks.com/matlabcentral/fileexchange/28689-hog-descriptor-for-matlab/content/HOG.m|
|HOG59	|sequential element of Histogram of Oriented Gradients (shape feature descriptors) for ROI	|	|HOG.m by O. Ludwig; MathWorks File Exchange; https://www.mathworks.com/matlabcentral/fileexchange/28689-hog-descriptor-for-matlab/content/HOG.m|
|HOG60	|sequential element of Histogram of Oriented Gradients (shape feature descriptors) for ROI	|	|HOG.m by O. Ludwig; MathWorks File Exchange; https://www.mathworks.com/matlabcentral/fileexchange/28689-hog-descriptor-for-matlab/content/HOG.m|
|HOG61	|sequential element of Histogram of Oriented Gradients (shape feature descriptors) for ROI	|	|HOG.m by O. Ludwig; MathWorks File Exchange; https://www.mathworks.com/matlabcentral/fileexchange/28689-hog-descriptor-for-matlab/content/HOG.m|
|HOG62	|sequential element of Histogram of Oriented Gradients (shape feature descriptors) for ROI	|	|HOG.m by O. Ludwig; MathWorks File Exchange; https://www.mathworks.com/matlabcentral/fileexchange/28689-hog-descriptor-for-matlab/content/HOG.m|
|HOG63	|sequential element of Histogram of Oriented Gradients (shape feature descriptors) for ROI	|	|HOG.m by O. Ludwig; MathWorks File Exchange; https://www.mathworks.com/matlabcentral/fileexchange/28689-hog-descriptor-for-matlab/content/HOG.m|
|HOG64	|sequential element of Histogram of Oriented Gradients (shape feature descriptors) for ROI	|	|HOG.m by O. Ludwig; MathWorks File Exchange; https://www.mathworks.com/matlabcentral/fileexchange/28689-hog-descriptor-for-matlab/content/HOG.m|
|HOG65	|sequential element of Histogram of Oriented Gradients (shape feature descriptors) for ROI	|	|HOG.m by O. Ludwig; MathWorks File Exchange; https://www.mathworks.com/matlabcentral/fileexchange/28689-hog-descriptor-for-matlab/content/HOG.m|
|HOG66	|sequential element of Histogram of Oriented Gradients (shape feature descriptors) for ROI	|	|HOG.m by O. Ludwig; MathWorks File Exchange; https://www.mathworks.com/matlabcentral/fileexchange/28689-hog-descriptor-for-matlab/content/HOG.m|
|HOG67	|sequential element of Histogram of Oriented Gradients (shape feature descriptors) for ROI	|	|HOG.m by O. Ludwig; MathWorks File Exchange; https://www.mathworks.com/matlabcentral/fileexchange/28689-hog-descriptor-for-matlab/content/HOG.m|
|HOG68	|sequential element of Histogram of Oriented Gradients (shape feature descriptors) for ROI	|	|HOG.m by O. Ludwig; MathWorks File Exchange; https://www.mathworks.com/matlabcentral/fileexchange/28689-hog-descriptor-for-matlab/content/HOG.m|
|HOG69	|sequential element of Histogram of Oriented Gradients (shape feature descriptors) for ROI	|	|HOG.m by O. Ludwig; MathWorks File Exchange; https://www.mathworks.com/matlabcentral/fileexchange/28689-hog-descriptor-for-matlab/content/HOG.m|
|HOG70	|sequential element of Histogram of Oriented Gradients (shape feature descriptors) for ROI	|	|HOG.m by O. Ludwig; MathWorks File Exchange; https://www.mathworks.com/matlabcentral/fileexchange/28689-hog-descriptor-for-matlab/content/HOG.m|
|HOG71	|sequential element of Histogram of Oriented Gradients (shape feature descriptors) for ROI	|	|HOG.m by O. Ludwig; MathWorks File Exchange; https://www.mathworks.com/matlabcentral/fileexchange/28689-hog-descriptor-for-matlab/content/HOG.m|
|HOG72	|sequential element of Histogram of Oriented Gradients (shape feature descriptors) for ROI	|	|HOG.m by O. Ludwig; MathWorks File Exchange; https://www.mathworks.com/matlabcentral/fileexchange/28689-hog-descriptor-for-matlab/content/HOG.m|
|HOG73	|sequential element of Histogram of Oriented Gradients (shape feature descriptors) for ROI	|	|HOG.m by O. Ludwig; MathWorks File Exchange; https://www.mathworks.com/matlabcentral/fileexchange/28689-hog-descriptor-for-matlab/content/HOG.m|
|HOG74	|sequential element of Histogram of Oriented Gradients (shape feature descriptors) for ROI	|	|HOG.m by O. Ludwig; MathWorks File Exchange; https://www.mathworks.com/matlabcentral/fileexchange/28689-hog-descriptor-for-matlab/content/HOG.m|
|HOG75	|sequential element of Histogram of Oriented Gradients (shape feature descriptors) for ROI	|	|HOG.m by O. Ludwig; MathWorks File Exchange; https://www.mathworks.com/matlabcentral/fileexchange/28689-hog-descriptor-for-matlab/content/HOG.m|
|HOG76	|sequential element of Histogram of Oriented Gradients (shape feature descriptors) for ROI	|	|HOG.m by O. Ludwig; MathWorks File Exchange; https://www.mathworks.com/matlabcentral/fileexchange/28689-hog-descriptor-for-matlab/content/HOG.m|
|HOG77	|sequential element of Histogram of Oriented Gradients (shape feature descriptors) for ROI	|	|HOG.m by O. Ludwig; MathWorks File Exchange; https://www.mathworks.com/matlabcentral/fileexchange/28689-hog-descriptor-for-matlab/content/HOG.m|
|HOG78	|sequential element of Histogram of Oriented Gradients (shape feature descriptors) for ROI	|	|HOG.m by O. Ludwig; MathWorks File Exchange; https://www.mathworks.com/matlabcentral/fileexchange/28689-hog-descriptor-for-matlab/content/HOG.m|
|HOG79	|sequential element of Histogram of Oriented Gradients (shape feature descriptors) for ROI	|	|HOG.m by O. Ludwig; MathWorks File Exchange; https://www.mathworks.com/matlabcentral/fileexchange/28689-hog-descriptor-for-matlab/content/HOG.m|
|HOG80	|sequential element of Histogram of Oriented Gradients (shape feature descriptors) for ROI	|	|HOG.m by O. Ludwig; MathWorks File Exchange; https://www.mathworks.com/matlabcentral/fileexchange/28689-hog-descriptor-for-matlab/content/HOG.m|
|HOG81	|sequential element of Histogram of Oriented Gradients (shape feature descriptors) for ROI	|	|HOG.m by O. Ludwig; MathWorks File Exchange; https://www.mathworks.com/matlabcentral/fileexchange/28689-hog-descriptor-for-matlab/content/HOG.m|
|Area_over_PerimeterSquared	|	|	||
|Area_over_Perimeter	|	|	||
|H90_over_Hflip	|	|	||
|H90_over_H180	|	|	||
|Hflip_over_H180	|	|	||
|summedConvexPerimeter_over_Perimeter	|	|	||
|rotated_BoundingBox_solidity	|	|	||
