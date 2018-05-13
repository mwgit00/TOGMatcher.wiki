# Welcome to the TOGMatcher wiki!

### The Matching Process

The input image is preprocessed with user configurable histogram equalization (CLAHE) and Gaussian blurring.  The 1st order X and Y derivatives of the input image are matched against the 1st order X and Y derivatives of the template image in two separate operations.  The final result is a pixel-by-pixel multiplication of the X and Y results.

The template matching method is **cv::TM_CORR_NORMED**.  It is ideal since all result values are in the range -1.0 to 1.0.  The range does not depend on the template as with some other methods.  The pixel-by-pixel multiplication values will also be in this range.  Although multiplying two numbers less than 1.0 results in a _smaller_ number, good matches in both X and Y will still result in _larger_ values than poor matches in X and/or Y.

The **cv::TM_CORR_NORMED** method also supports a masking operation.  The mask can eliminate the contribution of any template pixels that have insignificant gradients.  Template masking can be enabled or disabled in the test program.  In practice, the extra masking step seems to produce much better results.

### Template Source Images

In the demo application, all templates are generated from image files.  A template source image is a gray scale image with the shape of an object.  The object can be a single solid blob or a combination of solid blobs and blobs with holes.  A "binary" image with pixels of either pure black or pure white is the best starting point when creating a new template.  Images with varying shades of gray can also be used.

A threshold factor (0.0-1.0) can be applied when initializing a template from a gray image.  It determines which pixels are masked out.  For binary images, the threshold can be 0.0.  If a template is to be created from an image of a real object, this threshold may need to be larger in order to select only the strongest gradients for matching.

If the object to be detected is likely to be darker than its background, then it should be a black shape on a white background.  Otherwise it should be a white shape on a black background.  If an object's edge coincides with the source image's edge, then that edge will be excluded from the template matching.

Templates can be loaded from files or from **cv::Mat** images created during program execution.  The test program only loads templates from files.  **PNG** format is recommended.  The **data** folder in the repository contains examples of template source images.  Some are binary.  Some are varying shades of gray.
