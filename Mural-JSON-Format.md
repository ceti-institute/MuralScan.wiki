# Main List

The main mural listing should follow the format below. The `identifier` entry should have no spaces or special characters and should be used for file naming below.

```
{
    "murals": [
        {
            "artist": "Mural Artist",
            "title": "Mural Title",
            "identifier": "MuralIdentifier"
        },
    ]
}
```

# Individual Murals

The JSON metadata file for each Mural should follow the format below. The filename should be of the format `MuralIdentifier.json`.

```
{
    "svgUrl": "/murals/MuralIdentifier/MuralIdentifier.svg",
    "textureUrl": "/murals/MuralIdentifier/MuralIdentifier.png",
    "figures": [
        {
            "tag": "FigureName",
            "caption": "Figure Caption",
            "detail": "Detailed description of the figure.."
        },
    ]
}
```