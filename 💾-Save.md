## ▶️ `pom_save_to_ppm`
```cpp
int pom_save_to_ppm(const char *filename, const uint32_t* pixels, size_t width, size_t height)
```
This function saves an image with the given dimensions and pixel data to a PPM file with the given filename. The image is stored in the file in ASCII format. If the file cannot be opened or written to, the function returns -1 and prints an error message to stderr. Otherwise, the function returns 0.

Parameters:
- `filename`: the name of the PPM file to create.
- `pixels`: a pointer to an array of pixel data, where each pixel is represented as a 32-bit unsigned integer.
- `width`: the width of the image in pixels.
- `height`: the height of the image in pixels.

## ▶️ `pom_save_to_png`
```cpp
void  pom_save_to_png( const char *filename, const uint32_t *pixels, size_t width, size_t height)
```
This function saves an image with the given dimensions and pixel data to a PNG file with the given filename. If the file cannot be opened or written to, the function prints an error message to stderr and returns without creating a file.

Parameters:
- `filename`: the name of the PNG file to create.
- `pixels`: a pointer to an array of pixel data, where each pixel is represented as a 32-bit unsigned integer.
- `width`: the width of the image in pixels.
- `height`: the height of the image in pixels.


