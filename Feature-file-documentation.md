v2 Feature Files

|Fea2 column label | Description	| Units  | Additional resources    |
| --------- |:----------------------------------------:| -----:| ---------------------------------:|
|roi_number	|Region of interest (ROI) number, consecutive from original data acquisition	|NA	||
|Area	|cross-sectional area of largest contiguous blob in ROI	|squared pixels	|MATLAB regionprops function|
|Biovolume	|volume estimate for the largest blob, assuming cross-sections in the third dimension are locally circular (solid of revolution for simple shapes; distance map based for complex shapes)	|cubed pixels	|Moberg and Sosik 2012; doi: 10.4319/lom.2012.10.278|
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
