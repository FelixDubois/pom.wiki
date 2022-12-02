# There is 2 way to save your image 💾

## ▶️ Use the **ppm** format: ([Wiki](https://en.wikipedia.org/wiki/Netpbm#File_formats))
```cpp
int save_to_ppm(const char *filename, const uint32_t *pixels, size_t width, size_t height);
```

You must specify :
- _filename_ : the file name
- _pixels_ : the image data that you want to save
- _width_ : the image width
- _height_ : the image height

It return :
- _0_ if everything is ok 👍
- _-1_ if something went wrong 👎. You should see something on the console.

## ▶️ Use the **png** format: ([Wiki](https://en.wikipedia.org/wiki/Portable_Network_Graphics))
```cpp
void pom_save_to_png( const char *filename, const uint32_t *pixels, size_t width, size_t height)
```

You must specify :
- _filename_ : the file name
- _pixels_ : the image data that you want to save
- _width_ : the image width
- _height_ : the image height

If something went wrong 👎 an error should appear.