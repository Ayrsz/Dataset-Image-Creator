# Purpose
A scalable synthetic image dataset creator.

# Functions


## <grey>Blurs</grey>

### <grey>Gaussian blur</grey>
~~~python
0: generate_gaussian_blur(image, sigma, kernel_size)
~~~
#### Parameters:
- **image** (*numpy.ndarray*): Input image in NumPy format, with 3 color channels (BGR).
- **sigma** (*float*): Standard deviation of the Gaussian distribution.
- **kernel_size** (*int*): Size of the square kernel applied to the Gaussian filter (must be odd).

#### Return:
- **numpy.ndarray**: Image with the Gaussian blur effect applied.

#### How it works:
1. A Gaussian kernel of size `kernel_size x kernel_size` is generated.
2. The `cv.GaussianBlur` function is applied to the image using the standard deviation `sigma`.
3. The result is a smoothed image, reducing noise and small details.
---

### <grey>Motion blur</grey>
~~~python
1: generate_motion_blur(image, kernel_size)
~~~
#### Parameters:
- **image** (*numpy.ndarray*): Input image in NumPy format, with 3 color channels (BGR).
- **kernel_size** (*int*): Size of the kernel used to simulate motion blur (must be odd).

#### Return:
- **tuple[numpy.ndarray, numpy.ndarray, numpy.ndarray]**: Three images with motion blur applied in the **horizontal**, **vertical**, and **diagonal** directions.

#### How it works:
1. Three different kernels are created to apply the motion blur effect:
  - **Horizontal**: Creates a kernel with non-zero values along the center row.
  - **Vertical**: Creates a kernel with non-zero values along the center column.
  - **Diagonal**: Creates a kernel with values along the diagonal.
2. Each kernel is convolved with the original image using `cv.filter2D`, resulting in three blurred versions.
3. The resulting images represent the blur effect in different directions.



## <red>Noises</red>

### <red>Gaussian noise</red>

~~~python
2: generate_gaussian_noise(image, mean, variance)
~~~

#### Parameters:
- **image** (*numpy.ndarray*): Input image in NumPy format, with one or three channels.
- **mean** (*float*): Mean of the Gaussian distribution.
- **variance** (*float*): Variance of the Gaussian distribution.

#### Return:
- **numpy.ndarray**: Image with Gaussian noise added.

#### How it works:
1. Checks whether the image has only one channel (grayscale) or three channels.
2. Uses the `random.normal` function to generate a new matrix with the same shape as the original image from samples of a Gaussian distribution with `variance` and `mean`.
3. Returns the sum of the original image and the Gaussian distribution value matrix, generating noise in the image.

### <red>Uniform noise</red>

~~~python
3: generate_uniform_noise(image, limit)
~~~

#### Parameters:
- **image** (*numpy.ndarray*): Input image in NumPy format, with one or three channels.
- **limit** (*int*): Maximum limit of the values to be added to the original image.

#### Return:
- **numpy.ndarray**: Image with uniform noise added.

#### How it works:
1. Uses the `random.randint` function to generate a new matrix with the same shape as the original image from random numbers between 0 and `limit`*
2. Returns the sum of the original image and the random value matrix.
3. The returned image contains a greater amount of white noise.

**Note*: Since the intention is to generate white noise, this function does not generate values less than 0.


### <red>Speckle noise</red>
~~~python
4: generate_speckle_noise(image)
~~~
--- 

#### Parameters:
- **image** (*numpy.ndarray*): Input image in NumPy format, with one or three channels.
- **mean** (*float*): Mean of the Gaussian distribution.
- **variance** (*float*): Variance of the Gaussian distribution.

#### Return:
- **numpy.ndarray**: Image with speckle noise added.

#### How it works:
1. Checks whether the image has only one channel (grayscale) or three channels.
2. Uses the `random.normal` function to generate a new matrix with the same shape as the original image from samples of a Gaussian distribution with `variance` and `mean`.
3. Computes the sum of the original image and its own values multiplied by the Gaussian distribution value matrix:
        N = I + IG, where I is the original image and G is the Gaussian distribution matrix.
4. The returned image exhibits multiplicative noise.



### <red>Poisson noise</red>

~~~python
5: poisson_noise(image, bias)
~~~

#### Parameters:
- **image** (*numpy.ndarray*): Input image in NumPy format, with one or three channels.
- **bias** (*float*): Adjustment factor for the noise level. Higher values increase noise intensity (default
