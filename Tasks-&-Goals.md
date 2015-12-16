The tasks were split up in regards to programming solutions for each section. Both Mark and Noah worked on the complete solution for the edge detection and Sobel filters, as well as research for the bilateral filter. Mark completed the bilateral filter implementation, while Noah produced documentation using the research.

For edge detection, we used a gradient magnitude matrix on each section of 9 pixels (with 0-padding around the outside of the image). The purpose of this was to identify the points that act as “edges” for sections of an image (thus, the name edge detection), so that we could highlight those. Furthermore, since we are outputting a black and white image, we constrained the range to [-255, 255] using the formula Ex = (Ix+255)/510*255. For more information on edge detection, such as formulae and edge properties, check out the Wikipedia and MATLAB pages for it.

For Sobel filtering, we again focused on image sections, adding a scalar matrix to each individual pixel and its neighbors. The matrix we applied, G (see figure 1), was also normalized and the degree was computed. The normalization gave us the magnitude of the edge response sqrt(Ix2+Iy2). These were useful for the convolution mechanism that we applied twice (giving us images in figures 2 and 3).
 
picture pending

figure 1
 
picture pending

figure 2
 
picture pending

figure 3

The bilateral filter required a little more hefty computation, which we go into more detail on in Algorithms & Implementation. Other than the Paris/Durand solution, we also found a valid solution to work with off of GitHub (Bibliography, entry 3). Using these, we were able to pinpoint the important details, such as the orientation around the image histogram (range vs. domain-heavy filtering such as Sobel), and how to compute the normalization k(x,y).
Overall, after finalizing our edge detection and Sobel, and properly re-engineering the bilateral filter, we were able to get some very decent images. Compare the ones in figures 2 and 3 to those below (figures 4 and 5). The images may lose a small amount of clarity, but there is far less noise inside the “true” edges.
 
picture pending

figure 4
 
picture pending

figure 5
