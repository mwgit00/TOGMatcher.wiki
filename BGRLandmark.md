# Welcome to the BGRLandmark wiki!

### The Application

The application opens a console and a main viewer window.  The main viewer window must have focus (click anywhere in the window) to enable keypress control.  Press '?' to get a display of options.

There is little error checking.  All development was done in the Visual Studio debugging environment.  Considerable work may still be required to make a robust standalone application.

### The Landmark Identification Process

1. A template matching operation is performed on the gray-scale image with a 2x2 checkerboard pattern with a black square in the upper left.  This is the "positive" template.  The match method is **cv::TM_CCOEFF_NORMED**.  It produces results in the range -1.0 to +1.0.  If the match is close to +1.0 then it is a likely match to the positive template.  If the match is close to -1.0 then it is a likely match to the _inverse_ of the checkerboard pattern with the black square in the lower left.  This is the "negative" template.  The absolute value of the template matching result will have peaks for either pattern.
1. Morphological operations find local maxima and a region-of-interest (ROI) is extracted about each.
1. Thresholding is done to see if the ROI has a suitable contrast (pixel range) and to check if its minimum is indicative of having some black regions.  Low contrast and/or bright regions may still produce a strong correlation match but they are unlikely to be landmarks.
1. Each ROI undergoes gray scale conversion, median blurring, and histogram equalization.  A template match is done using **cv::TM_SQDIFF_NORMED** with either the positive or negative template as determined by the sign of the match in step 1.  This test for the proper shape is dissimilar from the initial test and should eliminate more false matches.
1. Color matching is performed.  BGR components are checked at the non-black corners.  Thresholding is done to check for sufficient range in the BGR components.  There must be enough difference between the max BGR and min BGR component to indicate the presence of something other than a shade of gray.
1. The BGR components are normalized to be between 0 and 1.  Ideally, the yellow, magenta, and cyan colors each have two saturated components (1) and a missing component (0).  In images from a real camera, the BGR components don't work this way but the zero component should still indicate the missing component and the best color match.
1. A final check is made to see if the color IDs of the bright squares are different from one another.  If this final test passes, it is highly likely that the ROI is a landmark pattern.
