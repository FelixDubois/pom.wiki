# Here is how you can draw ellipses !

## [Here](https://en.wikipedia.org/wiki/Ellipse) you can find the wikipedia page for ellipses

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
