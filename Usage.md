# Models

The main purpose of DucLib is to make it easier to add models and animations into the game. Lets start with models first.

## Types of models

There are basically three types of models in DucLib. First of all we have the non animatable model, this extends model directly and thus can be used for all types of entities including non living entities such as boats and other types of models. The class for this is `BaseDucModel`, if you use this you should probably use the DucRenderer, although you could also use other vanilla renderers. Although you could store an anonymous implementation in a public static final field in some centralized model class, it is probably better to create a seperate class for it just for readability. This is just preference though.

The second type of model is the `AnimatableDucModel`. You should use this model when you want to add a model with keyframe animations. When using this you can only animate livingEntities due to how the Keyframe animations work. If you use this you will have to use the `AnimatableDucRenderer`. You can also store this type of model inside of a public static final field, with this type of model it would be easier, because you don't have to implement any methods, although the convention is still to just create a seperate class extending `AnimatableDucModel`. When using an AnimatableDucModel, you can override `AnimatableDucModel#excludeAnimations` to exclude a specific animation from the default registration. This can be used when you for example want to have an animation which has a speed that changes based on some variable. you then register it yourself in the `AnimatableDucModel#SetupAnim` method, always call super here, and call it on the first line! (unless you want to do some jank shit but then it's not my problem if it breaks).






