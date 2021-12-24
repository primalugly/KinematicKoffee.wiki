For Kinematic Koffee, "Tied Functions" refer to commands that are as and at a specific animating bone at any given frame during an animation.

Users can set Tied Functions via the use of a json file.

the json file is to be set up like so 
(`-` denotes comments)
```
{
   "animations:"[
        {
            "animation_name": "anim_name"
            -Here the user can set the name of the 
            -animation they wish for the function to 
            -run during, it must contain no spaces and
            -must be surrounded by quotes,
            -
            -Alternatively the user can put "kikoarg:all" in quotes
            -to make the function run during any animation
            "bones":{
               "bone_name":{  -The user replace "bone_name" with the name of the 
                              -bone they want the function to run at, it 
                              -must contain no spaces and must be surrounded by quotes.
                              -
                              -Alternatively the user can use "kikoarg:root" in quotes
                              -to make the function run at the root of the model.       
                    "functions":[
                        {
                            "frame" : 1,
                            "frame_start": 1.50,
                            "frame_end": 2.50,
                            "position":[1,1,1],
                            "command": "function mydatapack:tied_functions/tied_function_1"
                        },  -Here the user can set the frame to run the function at using frame or 
                            - the frame to start running, the frame to stop running,
                            -the position relative to the bone and it's rotation, and the function to run,
                            -frame_start and frame_end are set in how many seconds, "position" is distance in whole
                            -blocks, and "command" is the command to run.
                            -
                            -all of these aside from "command" are optional
                            -frame_start and frame_end overwrite frame

                        {"command": "function mydatapack:tied_functions/tied_function_2"}
                            -here is an example of a tied function with only the
                            -the function value.
                    ]
                }
            }
        },
        {
            -The user can add as many animations to have tied functions,
            -but they must be seperated by commas
        }
    ]
}
```



Below is an functioning example of the a tied functions file.

Where `arm2` is the name of a bone, `rotate` is the name of an animation, and where `kiko:testcripts/script2` is the name of Minecraft Java function.

```
{
	"animations":[
		{
			"animation_name": "rotate",
			"bones":{
				"arm2":{
					"functions":[
					{
					"frame_start":3.25,
					"frame_end":6.34,
					"command": "say h"
					},
					{
					"command": "kiko:testscipts/script2"	
					}	
					]
				}
			}
		},
		{
		"animation_name": "kikoarg:all",
		"bones":{
				"kikoarg:root":{
					"functions":[
						{
							"command": "kiko:testscipts/script1"
						}	
					]
				}
			}
		}
	]
}
```