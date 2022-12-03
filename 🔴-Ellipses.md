# Here is how you can draw ellipses !

## [Here](https://en.wikipedia.org/wiki/Ellipse) you can find the wikipedia page for ellipses

### ▶️ Point in ellipse
```cpp
bool pom_is_in_ellipse(int x, int y, int x0, int y0, int a, int b, float angle)
```
You must specify :
- _x_ : your point's x coordinate
- _y_ : your point's y coordinate
- _x0_ : the ellipse origin x coordinate
- _y0_ : the ellipse origin y coordinate
- _a_ : semi-major axis (_rx_)
- _b_ : semi-minor axis (_ry_)
- _angle_ : the orientation of the ellipse (**in degrees**)

### ▶️ Draw
```cpp
void pom_draw_ellipse(uint32_t *pixels, size_t width, size_t height, int cx, int cy, int rx, int ry, uint32_t color)
```
You must specify :
- _pixels_ : the pixel array
- _width_ : the image width
- _height_ : the image height
- _cx_ : the x origin
- _cy_ : the y origin
- _rx_ : semi-major axis
- _ry_ : semi-minor axis
- _color_ : the drawing color (_hexadecimal format : 0xFFFFFFFF_)

### ▶️ Draw with angle
```cpp
void pom_draw_rotated_ellipse(uint32_t *pixels, size_t width, size_t height, int cx, int cy, int rx, int ry, float angle, uint32_t color)
```
You must specify :
- _pixels_ : the pixel array
- _width_ : the image width
- _height_ : the image height
- _cx_ : the x origin
- _cy_ : the y origin
- _rx_ : semi-major axis
- _ry_ : semi-minor axis
- _angle_ : the orientation of the ellipse (**in degrees**)
- _color_ : the drawing color (_hexadecimal format : 0xFFFFFFFF_)
