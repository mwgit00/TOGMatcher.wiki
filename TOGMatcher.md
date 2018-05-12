# Welcome to the TOGMatcher wiki!


### Template Source Images

A template source image is a gray scale image with the shape of an object.  The object can be a single solid blob or a combination of solid blobs and blobs with holes.  A "binary" image with pixels of either pure black or pure white is the best starting point when creating a new template.  It gives equal weight to all edges during template matching.  Images with varying shades of gray can also be used.  Edges with lighter contrast should get less weight during template matching.  _No testing has been done with template images that have varying shades of gray._

If the object to be detected is likely to be darker than its background, then it should be a black shape on a white background.  Otherwise it should be a white shape on a black background.  If an object's edge coincides with the source image's edge, then that edge will be excluded from the template matching.

Templates can be loaded from files or from **cv::Mat** images created during program execution.  The test program only loads templates from files.  **PNG** format is recommended.  The **data** folder in the repository contains examples of template source images.