1/11/2017

At this meeting a general direction has been decided for the project, cornerstones had been suggested and a course of action has been suggested to start the project off.
The first assignment would be to create a training set of pictures, which would comprise of TIFs of newspapers and the coordinates of the crop, this would either require some kind of script, a dedicated program or to be done manually.

The cornerstones of the project as of this meeting are: 
1. Automatic Crop
2. Automatic Date detection
3. Deletion of irrelevant data

It has been suggested that initially the focus will be on single page photographs, this will later be expanded to two page photos. 

For initial research relevant articles about image processing had been suggested, although at the current stage the project is thought about in terms of deep learning, some insight could be gained from traditional image processing techniques.

The following articles were suggested:

* [Separating compound figures in journal articles to allow for subfigure classification](https://www.researchgate.net/profile/Henning_Mueller2/publication/235335081_Separating_compound_figures_in_journal_articles_to_allow_for_subfigure_classification/links/02e7e525ea50c3a6b5000000/Separating-compound-figures-in-journal-articles-to-allow-for-subfigure-classification.pdf)

* [Detecting a Cell Using Image Segmentation](https://www.mathworks.com/help/images/examples/detecting-a-cell-using-image-segmentation.html)

* [Adaptive thresholding for binarization](https://blogs.mathworks.com/steve/2016/07/25/adaptive-thresholding-for-binarization/)

The most relevant of which is Separating compound figures in journal articles to allow for subfigure classification, as it deals with a somewhat similar issue.

4/11/2017
After reading through Separating compound figures in journal articles to allow for subfigure classification, it seems the most relevant information is text detection, for removal. I have decided to use matlab to create a training set for the learning algorithm.

14/11/2017
Writing the proposal, it seems there are several programms that partially solve our problem. 

15/12/2017
The way the dataset is created needs changed, I will be using feature detection to find the desired output in unprocessed images. The desired output will be cropped by manually.
[Template Matching](https://docs.opencv.org/2.4/doc/tutorials/imgproc/histograms/template_matching/template_matching.html)

23/12/2017
Attempting to single out the actual relevant page of the newspaper, the biggest challenge is trying seperating the current page and the part of the page next to it, that is also in the photo.

24/12/2017
In my current data, there's always a line seprating the relvant part of the page, if I use an opening function, it shold seperate the lines on the image and leave this line distinct enough so I can use it.

29.12.2017
The best way for cleaning up the images seems to be suing the opening morphological function. The results are mostly alright, however there are many 'noisy' areas.
[Morphological Functions](https://docs.opencv.org/trunk/d9/d61/tutorial_py_morphological_ops.html)

17/01/2018
Maybe try using edge/countour detection before using the opening function, keep the coordinates and try to clean the picture after the opening using those coordinates.
[OpenCV Contours](https://docs.opencv.org/3.3.1/d4/d73/tutorial_py_contours_begin.html)

24/01/2018
After finding largest connected component, we should use either skeltonize on median axis to ampifly the lines for the hough transform. For solving largest component connectivty issues use a rectangle around the entire image.
[OpenCV Hough](https://docs.opencv.org/2.4/doc/tutorials/imgproc/imgtrans/hough_lines/hough_lines.html)
[OpenCV Skeleton](http://felix.abecassis.me/2011/09/opencv-morphological-skeleton/)

21/02/2018
Meeting: Image to large for skeletize function, resizing the image might help, maybe try different sizing options(keep the skeletized data).
Also add a closing operator. Try RANSAC instead of skeletize.

12/03/2018
Decent results after scaling the images and running hough transform, however it is unclear how to progress because there are too many lines present and it is unclear how to differentiate bewtween 'noise' lines and acutaly needed ones.
As an alternative Dijkstra's shortest path algorithm came up again [Code example](https://stackoverflow.com/questions/43698577/calculating-the-shortest-path-between-two-points-in-a-bitmap-in-python) Bellman Ford and Vertibri are also viable if not better options.
The idea is that the entire image is a graph and each pixel is a node, an edge weight between two white pixels will cost less than between two black pixels, this will allow us to spot the line we are looking for.

17/03/2018
To actaully use a shortest path algorithm on an image I'll need to convert the images into graphs.

[Simple object recognition based on spatial relations and visual features represented using irregular pyramids](https://link.springer.com/article/10.1007/s11042-011-0938-3)

[Graph-Theoretical Methods in Computer Vision](http://www.cs.toronto.edu/~sven/Papers/graph02.pdf)

[Image Processing using Graphs](http://www.cb.uu.se/~filip/ImageProcessingUsingGraphs/LectureNotes/Lecture1.pdf)

19/03/2018
* Turn image into matrix and use dynamic programming, use simple synthetic image first for results. 
* Add histogram matching to all picures.

7/5/2018
The adjecancy matrix created from the image is too large, need to build the graph directly and try and run the shortest path then.

2/6/2018
The Shortest path is working in cases in which the seperating line is not borken up or broken up only lsightly,
need to find a way to get rid of the edges in the picture so that the path must go through the seperating line.
Possibly use a fourier transform to get rid of the edges.