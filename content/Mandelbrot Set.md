# Exploring the Mandelbrot Set

The Mandelbrot set is a fascinating fractal in complex dynamics, renowned for its beautiful and intricate patterns. This note explores its generation using Python.

## Formula Explanation

The Mandelbrot set is generated using the following formula:
$$Z_{n+1} = Z_n^2 + C$$
Here, $Z_n$  and $C$ are complex numbers. The set is defined by iterating this formula for each point $C$ in the complex plane. $Z$ starts with the $0 + 0i$ complex number. So, $Z_0 = 0 + 0i$. If the magnitude $|Z_n|$ exceeds 2 after a certain number of iterations `max_iter`, the point $C$ is considered outside the Mandelbrot set.

### `in_mandelbrot_set` Function

The `in_mandelbrot_set` function determines whether a given complex number {C(x ,y)} belongs to the Mandelbrot set. It initializes $Z$ to zero and iterates the formula $Z = Z^2 + C$ for a maximum number of iterations `max_iter`. If at any iteration the modulus of $Z$ exceeds 2, the function returns `False`, indicating that $C$ is not in the Mandelbrot set.
```python
def in_mandelbrot_set(c: Complex, max_iter: int = 1000) -> bool:
    z: Complex = Complex(0, 0)
    for _ in range(max_iter):
        z = (z*z) + c # the formula
        if z.modulus() > 2:
            return False
    return True

```
### `map_value` Function

The `map_value` function is used to map pixel coordinates to the corresponding complex plane coordinates. It linearly maps values from one range to another using the formula:
### $mapped\_value = \frac{(value - old\_min)}{(old\_max - old\_min)} \cdot (new\_max - new\_min) + new\_min$
Here's the implementation
```python
def map_value(value, old_min, old_max, new_min, new_max) -> float:
    return (value - old_min) / (old_max - old_min) * (new_max - new_min) + new_min
```

### `generate_set` Function

The `generate_set` function generates coordinates of points within the Mandelbrot set based on the specified `width`, `height`, and `max_iter` parameters. It iterates over each pixel in the given dimensions, converts pixel coordinates to complex plane coordinates using `map_value`, checks if each complex number is in the Mandelbrot set using `in_mandelbrot_set`, and collects coordinates of points that belong to the set.

## Python Code Implementation

```python
from complex_number import Complex
from tqdm import tqdm

def map_value(value, old_min, old_max, new_min, new_max) -> float:
    return (value - old_min) / (old_max - old_min) * (new_max - new_min) + new_min

def in_mandelbrot_set(c: Complex, max_iter: int = 1000) -> bool:
    z: Complex = Complex(0, 0)
    for _ in range(max_iter):
        z = (z*z) + c
        if z.modulus() > 2:
            return False
    return True

def generate_set(width: int, height: int, max_iter: int) -> list[tuple[int, int]]:
    mandelbrot_set: list[tuple[int, int]] = []
    with tqdm(total=width * height, desc="Generating Mandelbrot Set") as pbar:
        for x in range(width):
            for y in range(height):
                # Map pixel coordinates to complex plane coordinates
                real = map_value(x, 0, width, -2, 2)
                imaginary = map_value(y, 0, height, -2, 2)
                c = Complex(real, imaginary)
                
                # Check if the complex number is in the Mandelbrot set
                if in_mandelbrot_set(c, max_iter):
                    mandelbrot_set.append((x, y))
                
                pbar.update(1)
    return mandelbrot_set
```

I have added a progress bar with the help of `tqdm`
```python
with tqdm(total=width * height, desc="Generating Mandelbrot Set") as pbar:
```
and the progress bar updates after the evaluation of a single point `(x,y)` in the screen with this
```python
pbar.update(1)
```
