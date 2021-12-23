In order to summon the generated model, the player must run the function `function (namespace):animations/(model name)/create`

Models are summoned as a marker as a root of the model with armorstands for each bone. The armorstand will be riding an area effect cloud dependent on weather or not Area Effect Cloud interpolation was left on

***

In order to kill the generated model, the player must target the model with `type=minecraft:marker,tag=(namespace).(model name).root` and run the function `function (namespace):animations/(model name)/kill`

***

In order to make generated model start doing a specific animation, the player must target the model with `type=minecraft:marker,tag=(namespace).(model name).root`, then run the function `(namespace):animations/(model name)/(animation)/start` at the entity

for an example, where "kiko" is the `namespace`, "test_model" is the `model name` and "test_animation" is the `animation name`

```
execute as @e[type=minecraft:marker,tag=kiko.test_model.root] at @s run function kiko:animations/test_model/test_animation/start
```

***

In order to allow the generated model to do a specific animation, the player must first use the animation start function then target the model with `type=minecraft:marker,tag=(namespace).(model name).root,tag=(namespace).animation.(animation name)`, then run the function `(namespace):animations/(model name)/(animation)/tick` at the entity on a tickly basis

for an example, where "kiko" is the `namespace`, "test_model" is the `model name` and "test_animation" is the `animation name`, while the command is being ran in a Always Active Repeating Command Block

```
execute as @e[type=minecraft:marker,tag=kiko.test_model.root,tag=kiko.animation.test_animation] at @s run function kiko:animations/test_model/test_animation/tick
```

***

In order to stop a model doing a specific animation, the player must target the model with `type=minecraft:marker,tag=(namespace).(model name).root,tag=(namespace).animation.(animation name)`, then run the function `(namespace):animations/(model name)/(animation)/stop` at the entity

for an example, where "kiko" is the `namespace`, "test_model" is the `model name` and "test_animation" is the `animation name`

```
execute as @e[type=minecraft:marker,tag=kiko.test_model.root,tag=tag=kiko.animation.test_animation] at @s run function kiko:animations/test_model/test_animation/stop
```

***

To target the model in general, the user is to use `(namespace).(model name).root` as the selector tag and `minecraft:marker` as their type selector
