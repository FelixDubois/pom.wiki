## pom_fill

```cpp
void pom_fill(uint32_t* pixels, size_t width, size_t height, uint32_t color)
```
This function fills an image with the given dimensions and pixel data with a given color.

Parameters:
- pixels: a pointer to an array of pixel data, where each pixel is represented as a 32-bit unsigned integer. This array will be modified by the function.
- width: the width of the image in pixels.
- height: the height of the image in pixels.
- color: the color to fill the image with, represented as a 32-bit unsigned integer.

## pom_draw_circle

```cpp
void pom_draw_circle(uint32_t* pixels, size_t width, size_t height, int cx, int cy, int radius, uint32_t color)
```
This function draws a circle with the given radius and center coordinates on an image with the given dimensions and pixel data.

Parameters:
- pixels: a pointer to an array of pixel data, where each pixel is represented as a 32-bit unsigned integer. This array will be modified by the function.
- width: the width of the image in pixels.
- height: the height of the image in pixels.
- cx: the x-coordinate of the center of the circle.
- cy: the y-coordinate of the center of the circle.
- radius: the radius of the circle in pixels.
- color: the color to draw the circle with, represented as a 32-bit unsigned integer.

## pom_draw_line

```cpp
void pom_draw_line(uint32_t* pixels, size_t width, size_t height, int x0, int y0, int x1, int y1, uint32_t color)
```
This function draws a line between the given coordinates on an image with the given dimensions and pixel data. The line is drawn using Bresenham's line algorithm.

Parameters:
- pixels: a pointer to an array of pixel data, where each pixel is represented as a 32-bit unsigned integer. This array will be modified by the function.
- width: the width of the image in pixels.
- height: the height of the image in pixels.
- x0: the x-coordinate of the starting point of the line.
- y0: the y-coordinate of the starting point of the line.
- x1: the x-coordinate of the ending point of the line.
- y1: the y-coordinate of the ending point of the line.
- color: the color to draw the line with, represented as a 32-bit unsigned integer.

## pom_draw_rect

```cpp
void pom_draw_rect(uint32_t* pixels, size_t width, size_t height, int x0, int y0, int x1, int y1, uint32_t color)
```
This function draws a rectangle with the given coordinates on an image with the given dimensions and pixel data. The rectangle is drawn using the function pom_draw_line, which uses Bresenham's line algorithm to draw the lines.

Parameters:
- pixels: a pointer to an array of pixel data, where each pixel is represented as a 32-bit unsigned integer. This array will be modified by the function.
- width: the width of the image in pixels.
- height: the height of the image in pixels.
- x0: the x-coordinate of one of the corners of the rectangle.
- y0: the y-coordinate of one of the corners of the rectangle.
- x1: the x-coordinate of the opposite corner of the rectangle.
- y1: the y-coordinate of the opposite corner of the rectangle.
- color: the color to draw the rectangle with, represented as a 32-bit unsigned integer.
- fill: a boolean value indicating whether the rectangle should be filled with the given color. If true, the rectangle will be filled. Otherwise, only the outline will be drawn.

pom_fill_rect

```cpp
void pom_fill_rect(uint32_t* pixels, size_t width, size_t height, int x0, int y0, int x1, int y1, uint32_t color)
```
This function fills a rectangle with the given coordinates on an image with the given dimensions and pixel data with the given color.

Parameters:
- pixels: a pointer to an array of pixel data, where each pixel is represented as a 32-bit unsigned integer. This array will be modified by the function.
- width: the width of the image in pixels.
- height: the height of the image in pixels.
- x0: the x-coordinate of one of the corners of the rectangle.
- y0

## pom_draw_triangle
```cpp
void pom_draw_triangle(uint32_t* pixels, size_t width, size_t height, int x0, int y0, int x1, int y1, int x2, int y2, uint32_t color)
```
This function draws a triangle on an image with the given dimensions and pixel data. The triangle is drawn using the function pom_draw_line, which uses Bresenham's line algorithm to draw the lines.

Parameters:
- pixels: a pointer to an array of pixel data, where each pixel is represented as a 32-bit unsigned integer. This array will be modified by the function.
- width: the width of the image in pixels.
- height: the height of the image in pixels.
- x0: the x-coordinate of the first vertex of the triangle.
- y0: the y-coordinate of the first vertex of the triangle.
- x1: the x-coordinate of the second vertex of the triangle.
- y1: the y-coordinate of the second vertex of the triangle.
- x2: the x-coordinate of the third vertex of the triangle.
- y2: the y-coordinate of the third vertex of the triangle.
- color: 


