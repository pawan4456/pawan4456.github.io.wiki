## Correlation and Convolution:
[link](http://www.cs.umd.edu/~djacobs/CMSC426/Convolution.pdf)
These are basic operations that we perform to extract information from Images
They have two key features linear and shift invariant 
- Shift Invariant: We perform same operation at each and every point in the image
- Linear: We replace each pixel with a linear combination of its neighbours 

## Average:
-Mean
-Weighted Mean
## Gaussian Filter
-Centre Pixels have more weight 
## Properties of Gaussian
-Most common natural model
-Smooth function, it has infinite number of derivatives
-It is Symmetric
-Fourier Transform of Gaussian is Gaussian
-Convolution of Gaussian with itself is Gaussian
-Gaussian is separable, 2D convolution can be performed by two 1D convolutions
## Different types of Filters
- Gaussian vs Averaging
-Noise Filtering
-Box Filter
-shifting filter 
-sharpening filter
-sobel detector(for vertical edges)
-Median filter
## Key Properties of linear filters
-linearity filter(f1+f2) = filter(f1)+filter(f2)
-shift invariant filter(shift(f))=shift(filter(f)) 
## Noise
-Salt and pepper noise
-Gaussian noise
