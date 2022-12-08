Each mural added to MuralScan requires three files:

* An undistorted image of the mural at the appropriate scale. 
* An SVG file outlining important "Figures" in the image.
* A JSON file that contains metadata for the mural and its Figures.

# Mural Image

* Create a flat, undistorted image of the mural.
* Should be saved at a scale of 1 pixel : 1 millimeter (or some easy multiple of that ratio).
* Save as a high resolution PNG or JPG.

# SVG Layers

* Create an SVG file in Illustrator using the above image as a base layer.
* Create a "Main" layer to contain individual Figures.
* Create a path or compound path outlining each Figure and give it a unique name.
* Please see SVG files in this repository for examples.

# JSON Data

* Create a JSON with an entry for each Figure.
* Please see JSON files in this repository for examples.

# Adding Assets

* The above assets should be stored in [`/static/murals`](https://github.com/ceti-institute/MuralScan/tree/main/static/murals).
* An entry should be added to the main [`/static/murals.json`](https://github.com/ceti-institute/MuralScan/blob/main/static/murals.json) file.