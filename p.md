## Mandelbrot set

The Mandelbrot set's discovery first started with studies on Kleinian groups: A discrete subgroup $\Gamma$ of the group of all fractional-linear mappings of the extended complex plane $\bar C$ that acts properly discontinuous. 

The Mandelbrot set, is a fractal, an infinitely ramified mathematical object that contains structure 
within structure within structure. In 1980 Benoit Mandelbrot was the first to really create high-quality visualizations of the set.

The definition of the Mandelbrot set is in terms of complex numbers as follows.
Consider the equation

$$z' = z^2 + c$$

where $z$ is a complex number and $c$ is a complex constant. For any given value of
$c$ this equation turns an input number z into an output number $z'$. 

The repeated iteration of this equation is what creates this "structure within a structure" or the fractal.

The Mandelbrot set is the set of points in the complex plane that satisfies the following definition:

_For a given complex value of c, start with z = 0 and iterate repeatedly. If the
magnitude |z| of the resulting value is ever greater than 2, then the point in the
complex plane at position c is not in the Mandelbrot set, otherwise it is in the set._

If we are trying to determine whether a given complex value results in a value greater than two, this could easily mean we have to iterate infinitely many times. Since this is not realistic, we choose a larger number (like 100) and iterate this many times. If the complex value never gives a number greater than 2 then it is in the set.


```python
import numpy as np
import matplotlib.pyplot as plt
from numba import jit

np.warnings.filterwarnings("ignore")

@jit
def complex_matrix(xmin, xmax, ymin, ymax, pixel_density):
    
    """This function creates complex matrix enclosed in rectangular area defined by four parameters"""
    """np.linspace returns evenly spaced numbers over a specified interval."""
    
    #real part of complex number is represented by x-axis displacement
    re = np.linspace(xmin, xmax, int((xmax - xmin) * pixel_density))
    
    #imaginary part of complex number is represented by y-axis displacement
    im = np.linspace(ymin, ymax, int((ymax - ymin) * pixel_density)) 
    
    return re[np.newaxis, :] + im[:, np.newaxis] * 1j #np.newaxis adds dimension to array

```


```python
def is_stable(c, num_iterations):
    
    """For a given complex matrix c, start with z = 0 and iterate repeatedly. 
    If the magnitude |z| of the resulting value is ever greater than 2, then the 
    point in the complex plane at position c is not in the Mandelbrot set, otherwise it is in the set."""
    
    z = 0
    for _ in range(num_iterations):
        z = z ** 2 + c #creates sequence. If abs(z) greater than two, sequence is unbounded
    return abs(z) <= 2 #note that the modulus of a complex number is its distance (displacement) from zero, so abs(z) is used
```


```python
c = complex_matrix(-2, 2, -2, 2, pixel_density=512)

fig = plt.subplots(figsize=(10,10), dpi=150)

plt.imshow(is_stable(c, num_iterations=20), cmap="binary") #Displays data as image, points in black are in the set.
plt.gca().set_aspect("equal") #sets axes to be equal
plt.axis("off") #removes lines and labels
plt.tight_layout() #used to automatically adjust subplot parameters to give specified padding.

plt.show()
```

![image](https://user-images.githubusercontent.com/89173347/204728970-547cbe81-4e5a-4f97-8dd0-068dda8a5ddf.png)

    
![png](output_3_0.png)
    


Thanks to NumPy’s vectorization, you can pass the matrix as a single parameter, c, and perform the calculations on each element without having to write explicit loops. This is what the is_stable function does

## Julia Set

Julia sets, discovered by French mathematician Gaston Julia several decades before Mandelbrot. He founded the modern theory of holomorphic dynamics, which eventually inspired the study if Kleinian groups. 

Julia sets and the Mandelbrot set are closely related because you can obtain them through the same recursive formula, only with different sets of starting conditions. Instead of starting with $z=0$ while testing different complex numbers, we now set c as a fixed constant while z changes. While there’s only one Mandelbrot set, there are infinitely many Julia sets.

| | Mandelbrot | Julia | 
| --- | -- -| --- |
| z | 0 | different candidates | 
| c | different candidates | fixed |

One way to visualize the dynamics of the map on the plane is to color points based on whether they escape to infinity or are bounded. 


```python
# Python code for Julia Fractal
from PIL import Image
   
# driver function
if __name__ == "__main__":
    
    # setting the width, height and zoom 
    # of the image to be created
    w, h, zoom = 1920,1080,1
   
    # creating the new image in RGB mode
    bitmap = Image.new("RGB", (w, h), "white")
  
    # Allocating the storage for the image and
    # loading the pixel data.
    pix = bitmap.load()
     
    # setting up the variables according to 
    # the equation to create the fractal
    cX, cY = -0.7, 0.27015
    moveX, moveY = 0.0, 0.0
    maxIter = 255
   
    for x in range(w):
        for y in range(h):
            zx = 1.5*(x - w/2)/(0.5*zoom*w) + moveX
            zy = 1.0*(y - h/2)/(0.5*zoom*h) + moveY
            i = maxIter
            while zx*zx + zy*zy < 4 and i > 1:
                tmp = zx*zx - zy*zy + cX
                zy,zx = 2.0*zx*zy + cY, tmp
                i -= 1
  
            # convert byte to RGB (3 bytes), kinda 
            # magic to get nice colors
            pix[x,y] = (i << 21) + (i << 10) + i*8
  
    # to display the created fractal
    bitmap.show()
```

![Screen%20Shot%202022-11-26%20at%209.13.05%20PM.png](attachment:Screen%20Shot%202022-11-26%20at%209.13.05%20PM.png)

Sources: 

https://realpython.com/mandelbrot-set-python/

http://pi.math.cornell.edu/~lipa/mec/lesson5.html

https://www.geeksforgeeks.org/julia-fractal-python/

https://encyclopediaofmath.org/wiki/Kleinian_group


```python

```
