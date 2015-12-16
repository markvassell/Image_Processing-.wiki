Finding solutions for the edge detection and Sobel filters was easy, as we both had completed them in CImg and openCV, respectively. However, finding any existing C++ implementations of a bilateral filter proved to be much more difficult. As our project is an exercise in creating and learning about the bilateral filter, we could not use the existing bilateral_blur in-built functions. We devised a solution to this, though, using the code repositories listed above.

Filtering by most respects usually involves working with the domain of an image, editing and scaling matrices of pixels directly. Bilateral filtering adds a new dynamic to the mix by looking at the range of values that represent an image as well.

Firstly, we must look at the Gaussian blur (Wikipedia), as it is similar to the bilateral filter in many aspects. In a Gaussian blur, you convolute an image in a linear manner, that is, you take the weighted average of a pixel’s neighbors, run it through a 2d matrix, and blur the center pixel appropriately. Figure 6 illustrates a single pass of Gaussian blur.
 
picture pending

figure 6

When looking at the bilateral filter, you keep the concept of a weighted average, but are instead filtering in a nonlinear manner. Using a normalization facter Wp = Sum(Gsigma(s)Gsigma(r)), where G represents special Gaussian and range Gaussian, respectively, you are able to gather smoother, more preserved edges in an image. Increasing sigma(s) would smooth larger features and increasing sigma(r) blurs the image (a higher value would cause the image to be more like Gaussian blur, see Bibliography entry 4).

Basically, a bilateral filter smooths an image while preserving its edges, which is drastically important to the success of our algorithm. Our implementation built this as a function that takes in values for the sigma’s and spits out a filtered image for use in the double-convolution with Sobel filtering. Interestingly, adjusting the sigma values affects the quality uniquely for each image. Some images look better with a high r value and some look better with a very low s value. Compare the images from figure 7 below. The left image has higher values, and is far more suitable.
 
picture pending

figure 7
