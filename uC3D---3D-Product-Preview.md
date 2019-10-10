# What is uC3D?
uC3D (stands for "You See 3D", duh) is a technology that renders variable data print ready designs on top of 3D models.  
It allows you to present the finished product to your customer as it would look in real life.  

# Where do I start?  
The first thing you'll need is a dieline.
This dieline will be the base for the VDP template and for the 3D model.

To be able to present your products in 3D, you need a 3D models in a Collada format.    
There are a few options to obtain such 3D models:  
1. Create a dieline in Illustrator and fold it using a tool like Origami or Esko
2. Create a 3D model from a dieline using a 3D modeling tool like Blender. You can also purchase a 3D model and adapt it to your needs.

The dieline will also be used to create an InDesign template that will eventually be used to create variable print ready PDFs and their PNG equivalents for 3D preview.

Once you have the Indesign (or XLIM) ready in uProduce and a 3D model, you'll be ready to create a product in uStore.  
This product requires configuration of the 3D representation in a JSON format.

# JSON who?
JSON is a format similar to XML. In uC3D it tells uStore how to render the 3D model and has the following format:  
```
{
    "materials":
    [{
            "materialName": "Material1",
            "mapFileIndex": 1,
            <advancedMaps>,
            "default3dCharacteristics": ["default"],
            "materialSelection": ["dial1", "dial2"],
            <staticAttributes>
        }, 
        <more materials>
    ],
    "runAnimation": false,
    "sceneBackground": "ffffff",
    "tilt": { "x": 0, "y": 0, "z": 0 },
    "rotationSpeed": 3,
    "lightingColor": "ffffff",
    "lightingBrightness": 1,
    "addSurroundingLights": false
}
```

**advancedMaps**:  
```
    "roughnessMapFileIndex": 2,
    "metalnessMapFileIndex": 3,
    "bumpMapFileIndex": 4,
    "alphaMapFileIndex": 5,
    "normalMapFileIndex": 6,
    "displacementMapFileIndex": 7,
```

**staticAttributes**:
```
    "aoMapIntensity": null,
    "bumpScale": null,
    "color": null,
    "displacementBias": null,
    "displacementScale": null,
    "emissive": null,
    "emissiveIntensity": null,
    "envMapIntensity": null,
    "mapsRepeatType": null,
    "metalness": null,
    "normalScale": null,
    "opacity": 1,
    "roughness": null,
    "transparent": false,
    "defaultMaps": {
        <mapList>
    }    
    "maps": {
        <mapList>
    }
```

**mapList**:
```
    "aoMap": "",
    "alphaMap": "",
    "bumpMap": "",
    "displacementMap": "",
    "emissiveMap": "",
    "envMap": "",
    "map": "",
    "metalnessMap": "",
    "normalMap": "",
    "roughnessMap": ""
    }
```