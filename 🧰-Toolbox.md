## ▶️ `pom_swap`

```cpp
void pom_swap(int &a, int &b)
```
This function swaps the values of a and b.

Parameters:
- `a`: an integer value that will be swapped with b.
- `b`: an integer value that will be swapped with a.


## ▶️ `pom_rotate_point`

```cpp
void pom_rotate_point(int &x, int &y, int &x0, int &y0, float angle)
```
This function rotates the point (x, y) around the point (x0, y0) by the given angle angle. The rotated coordinates are stored in x and y.

Parameters:
- `x`: the x-coordinate of the point to rotate.
- `y`: the y-coordinate of the point to rotate.
- `x0`: the x-coordinate of the point around which to rotate.
- `y0`: the y-coordinate of the point around which to rotate.
- `angle`: the angle of rotation, in radians.

## ▶️ `pom_is_in_triangle`
```cpp
bool pom_is_in_triangle(int x, int y, int x0, int y0, int x1, int y1, int x2, int y2)
```
This function checks if the point (x, y) is inside the triangle formed by the points (x0, y0), (x1, y1), and (x2, y2). It returns true if the point is inside the triangle, and false otherwise.

Parameters:
- `x`: the x-coordinate of the point to check.
- `y`: the y-coordinate of the point to check.
- `x0`: the x-coordinate of the first point of the triangle.
- `y0`: the y-coordinate of the first point of the triangle.
- `x1`: the x-coordinate of the second point of the triangle.
- `y1`: the y-coordinate of the second point of the triangle.
- `x2`: the x-coordinate of the third point of the triangle.
- `y2`: the y-coordinate of the third point of the triangle.

## ▶️`pom_is_in_ellipse`

```cpp
bool pom_is_in_ellipse(int x, int y, int x0, int y0, int a, int b, float angle)
```
This function checks if the point (x, y) is inside the ellipse with center (x0, y0), semi-major axis a, semi-minor axis b, and angle of rotation angle. It returns true if the point is inside the ellipse, and false otherwise.

Parameters:
- `x`: the x-coordinate of the point to check.
- `y`: the y-coordinate of the point to check.
- `x0`: the x-coordinate of the center of the ellipse.
- `y0`: the y-coordinate of the center of the ellipse.
- `a`: the semi-major axis of the ellipse.
- `b`: the semi-minor axis of the ellipse.
- `angle`: the angle of rotation of the ellipse, in radians