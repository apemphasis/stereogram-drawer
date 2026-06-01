# Stereogram Drawer

## Description
A tool written in Go for generating stereograms from depth maps. It processes an input depth map image (`test.png`) and outputs a cross-eyed stereogram image (`geo_stereogram.png`) by shifting pixels horizontally based on their depth values.

## Usage
Ensure you have Go installed on your system.

1. Place your depth map image in the project directory and name it `test.png`.
2. Run the program:
   ```bash
   go run main.go
   ```
3. The generated stereogram will be saved as `geo_stereogram.png` in the same directory.

## Installation
1. Clone the repository:
   ```bash
   git clone https://github.com/apemphasis/stereogram-drawer
   ```
2. Navigate to the directory:
   ```bash
   cd stereogram-drawer
   ```

## Links
- Repository: [GitHub](https://github.com/apemphasis/stereogram-drawer)