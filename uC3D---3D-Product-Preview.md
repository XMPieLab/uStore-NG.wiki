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
**materialName** - A name of a material of the 3D model you want to control. "default" denotes the first material found in the model. The name is case sensitive.   
**mapFileIndex** - The position of the page that is composed by InDesign/XLIM that contains the design to be used for the material. 1 denotes the first page.  
**<advancedMaps>** - more pages in InDesign/XLIM that can control a lot of aspects dynamically. See below.  
**default3dCharacteristics** - the default material characteristics to load for this material, denoted by the name of the record in Presets > Global Configuration > 3D Characteristics table. These characteristics are applied first, and then may be overridden by other configurations.  
**materialSelection** - names of Dials that can affect the characteristics of the material. The selected value of such dial is then searched as the name in Presets > Global Configuration > 3D Characteristics table, and the corresponding properties are applied on the model.  
**&lt;staticAttributes&gt;** - attributes that affect the characteristics of the material statically (as opposed to dynamically from InDesign/XLIM)  
**runAnimation** - if the 3D model contains an animation (like folding and unfolding), should uStore play this animation. Gets true or false.  
**sceneBackground** - background color behind the 3D model in hex color code.  
**tilt** - tilting the model around the x,y or z axis. Useful when the model is "lying down".   
**rotationSpeed** - The speed of the rotation around the Z axis. 0 denotes no rotation. accepted values are integers between 1 to 6 which represent slow to fast speeds.  
**lightingColor** - The color of the ambient light in hex color code.  
**lightingBrightness** - the brightness of the ambient light. Accepted values are decimals between 0 for dim to 2 for bright light.  
**addSurroundingLights** - add spot lights around the 3D model. true or false.  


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