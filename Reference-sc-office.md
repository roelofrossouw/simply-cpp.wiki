# Reference: sc-office

```cpp
#include <office.h>
```

CMake: `find_package(sc-office CONFIG REQUIRED)`, target `sc::sc-office` (static) or
`sc::sc-office-shared`. apt: `simply-cpp-office-dev`. First release: 1.0.0. Guide:
[Office documents](Office). Namespace `sc::office`.

## sc::office::picture

| Name | Description |
|---|---|
| `std::string name;` | Its file name in the document (`"image1.png"`). |
| `std::string bytes;` | Its file's bytes, as stored. |
| `bool raster() const;` | Whether it's an image sc-image reads (JPEG, PNG, GIF, BMP, TIFF, WebP), rather than a drawing (EMF, WMF, SVG), by its name. |

## sc::office::word

| Signature | Description |
|---|---|
| `std::vector<picture> images(const std::filesystem::path &docx);` | The pictures in a Word document: those in its text first, in the order they appear (each once), then any others it holds (in headers and footers, or not placed). Throws `std::runtime_error` for a file that isn't a `.docx` (not a ZIP archive, or no `word/document.xml`). |
| `std::vector<picture> images_in(std::string docx);` | The same, for a `.docx` held in memory. |
