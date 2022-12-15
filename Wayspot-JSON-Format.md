This project uses the Lightship VPS system to anchor virtual content to real-world locations. The position returned by the VPS system is by default an arbitrary location in space. To set a more meaningful offset (to anchor a virtual mural to a real mural, for example) make an entry in `wayspots.json`.

* `WayspotName` must match the name provided by 8th Wall in the ["GeoSpatial Browser"](https://www.8thwall.com/docs/web/#managing-wayspots). 
* `WayspotLabel` is just a friendly name for the Wayspot.
* `Offset` is a position/scale/rotation offset relative to the Wayspot's origin.

Determining the proper offset is a bit fussy. The most straightforward way is to download the GLB file associated with a given Wayspot from the GeoSpatial Browser. Then bring that file into a 3D application like Blender and position an object in the scene to find the proper offset.

```json
{
    "WayspotName": {
        "label": "WayspotLabel",
        "offset": {
            "position": {
                "x": -3.4342,
                "y": 0.263576,
                "z": -5.31372
            },
            "rotation": {
                "x": 0,
                "y": 0.9998188433,
                "z": 0
            },
            "scale": {
                "x": 1,
                "y": 1,
                "z": 1
            }
        }
    }
}
```

## Learn More About Wayspots
* [8th Wall's Lightship VPS Documentation](https://www.8thwall.com/docs/web/#lightship-vps)