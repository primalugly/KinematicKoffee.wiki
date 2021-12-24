**As of writing (11/14/2021) Kinematic Koffee only supports the Minecraft Bedrock format for models and animations and only works on Windows OS(Only tested on Windows 10, any other versions compatibility is unkown).**


***

Below is an exmaple of the program in use

![](https://user-images.githubusercontent.com/41960298/143535431-11db2e43-b8ee-49c0-888f-b146f2760d04.png)

The following is a breakdown of what everything seen does.


***
**Namespace**

The `Namespace` inputted by the user determines the name used for selector tags in game and the name of functions. By default it is set to "kiko"

***
**Model file**

The `Model File` is the path to the json file exported by blockbench when exporting a Bedrock model, the path can either be set by inputting it by text or using the edit button next to the textbox. This is necessary for the program to output any files.

[Read limitations on the Model File here.](https://github.com/primalugly/KinematicKoffee/wiki/Model-Limitations)

***
**Animation file**

The `Animation File` is the path to the json file exported by blockbench when exporting a Bedrock animation(s), the path can either be set by inputting it by text or using the edit button next to the textbox. This is necessary for the program to output any files.

[Read limitations on the Animation File here.](https://github.com/primalugly/KinematicKoffee/wiki/Animation-Limitations)

***
**.json file to add CMD to**

The `.json file to add CMD`(custom model data)` to` is the path of what vanilla minecraft item the user wishes to add the neccecary custom model data to. Below is the basic example of *structure_block.json*, an example of one of these files

`file name: structure_block.json`
```
{
  "parent": "block/structure_block"
}
```

The name of the file must remain unedited after taking it from the vanilla minecraft java resources. Other overrides can exist in the file prior to use.

***
**Number to start CMD from**

the `Number to start CMD`(custom model data)` to` is the integer the user must input in order to determine what value custom model data generation in the previously mentioned `.json file to add CMD to` starts at. The user must input whole non-negative numbers that are less than 1,000,000,000. Inputting invalid characters will automatically delete the invalid characters. 

For example of use: If the user were to set the field to 390000 and set the previous field to the previous `structure_block.json` example, the output item file would look like this:


``Where model.geo is the name of the model, arm1, arm2, arm3, arm4 are individual bones in the model, and the namespace is set to test.``
```
{
  "parent": "block/structure_block",
  "overrides": [
    {
      "predicate": {
        "custom_model_data": 390000
      },
      "model": "test:entity/model.geo/arm1"
    },
    {
      "predicate": {
        "custom_model_data": 390001
      },
      "model": "test:entity/model.geo/arm2"
    },
    {
      "predicate": {
        "custom_model_data": 390002
      },
      "model": "test:entity/model.geo/arm3"
    },
    {
      "predicate": {
        "custom_model_data": 390003
      },
      "model": "test:entity/model.geo/arm4"
    }
  ]
}
``` 

***
**Texture File**

The `Texture File` is the path to the png file exported by blockbench when exporting a texture for a Bedrock model, the path can either be set by inputting it by text or using the edit button next to the textbox. This is necessary for the program to output any files.

[Read limitations on the Texture file here.](https://github.com/primalugly/KinematicKoffee/wiki/Texture-Limitations)

***
**Output folder**

The `Output folder` determines where the program generates the datapack and resource pack files. If unchanged the output will be set to a folder called `output` at the root of what folder the program is running in. the datapack generates as a folder under the name `datapack` and the resourcepack generates as a folder under the name `resourcepack`

***
**Tied Functions File**

[``Tied Functions`` can be read on in detail here.](https://github.com/primalugly/KinematicKoffee/wiki/Tied-Functions) Tied functions are optional and the program will properly run without them.

***
*Area Effect Cloud Interpolation*

`Area Effect Cloud Interpolation` is a technical setting that determines weather or not the armorstands that display the model ride an area effect cloud. 

Keeping this setting enabled causes position of the model to update as fast as possible and keeps the rotation of the model accurate to what it is set to. 

Disabling it reduces performance impact but causes the position and rotation of some bones to lag behind others.

Enabled is recommended for things such as entities that a small amount will exist of like bosses or minibosses.

Disabled is recommended for things such as anything stationary  that does not need to update its rotation frequently or for mobs that will exist in a large quantity

***

**
To note: if a user is adding a new animated model to a datapack that already uses Kinematic Koffee, the user will have to manually merge functions/animations/load
**