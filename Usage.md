# Models

The main purpose of DucLib is to make it easier to add models and animations into the game. Lets start with models first.

## Types of models

There are basically three types of models in DucLib. First of all we have the non animatable model, this extends model directly and thus can be used for all types of entities including non living entities such as boats and other types of models. The class for this is `BaseDucModel`, if you use this you should probably use the DucRenderer, although you could also use other vanilla renderers. Although you could store an anonymous implementation in a public static final field in some centralized model class, it is probably better to create a seperate class for it just for readability. This is just preference though.

The second type of model is the `AnimatableDucModel`. You should use this model


