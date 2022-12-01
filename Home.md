# Welcome to the **pomme 🍎** wiki!

## Available functions :

### ▶️ **Save to ppm** ([Wiki](https://en.wikipedia.org/wiki/Netpbm#File_formats))
Allow you to save you image to a _**ppm**_ file format
```cpp
static int save_to_ppm(const char *filename, const uint32_t *pixels, size_t width, size_t height);
```

You must specify :
- _filename_ : the file name
- _pixels_ : the image data that you want to save
- _width_ : the image width
- _height_ : the image height

It return :
- _0_ if everything is ok 👍
- _-1_ if something went wrong 👎. You should see something on the console.
### ▶️ **Fill**
Allow you to completely cover your image with a specific color 
```cpp
static void fill(uint32_t *pixels, size_t width, size_t height, uint32_t color);
```

You must specify :
- _pixels_ : the image data that you want to save
- _width_ : the image width
- _height_ : the image height
- _color_ : the color you want your image to be filled with 🖌️

