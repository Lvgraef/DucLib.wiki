# Models

The main purpose of DucLib is to make it easier to add models and animations into the game. Lets start with models first.

## Types of models

### BaseDucModel

There are basically three types of models in DucLib. First of all we have the non animatable model, this extends model directly and thus can be used for all types of entities including non living entities such as boats and other types of models. The class for this is `BaseDucModel`, if you use this you should probably use the DucRenderer, although you could also use other vanilla renderers. Although you could store an anonymous implementation in a public static final field in some centralized model class, it is probably better to create a seperate class for it just for readability. This is just preference though.

### AnimatableDucModel

The second type of model is the `AnimatableDucModel`. You should use this model when you want to add a model with keyframe animations. When using this you can only animate livingEntities due to how the Keyframe animations work. If you use this you will have to use the `AnimatableDucRenderer`. You can also store this type of model inside of a public static final field, with this type of model it would be easier, because you don't have to implement any methods, although the convention is still to just create a seperate class extending `AnimatableDucModel`. When using an AnimatableDucModel, you can override `AnimatableDucModel#excludeAnimations` to exclude a specific animation from the default registration. This can be used when you for example want to have an animation which has a speed that changes based on some variable. you then register it yourself in the `AnimatableDucModel#SetupAnim` method, always call super here, and call it on the first line! (unless you want to do some jank shit but then it's not my problem if it breaks).

### Vanilla Model

The last type of model doesn't have it's own class. If you want to use a model with vanilla type animations, like a new type of zombie with regular leg swing movement, you can just use a regular model class. You just have to use `BaseDucModel#getLakeDefinition` when registering the layers! you can use all the vanilla renderers with this, because you are just using a vanilla model. you could use this if you have no animations too, just leave the setupAnim method empty in that case.

## How to define the model.

There are 2 ways to define the model. You can do it with a json file (either geckolib or bedrock json format). Or you could just use the java method, which I don't know why you would want to do so except for when you only want the json animations but not the json models.

If you want to use the java method it is the exact same as any other java entity.

The json way is slightly different, you will have to register the layer in the `RegisterLayerDefinitions` event and then use `BaseDucModel.getLakeDefinition` as the supplier. You put the resourceLocation of the model file as the parameter for this method!

You have to put the models in resources/assets/modid/duclings/models.

## Replacing an existing model.

DucLib provides a way to replace existing models, from other mods and from vanilla.

**WARNING: THIS FEATURE IS STILL VERY W.I.P. SO EXPECT BUGS.**

As of 6-2-2023 this feature DOES NOT WORK YET. If you will try to use it YOU WILL crash the game... this wiki entry is purely here so I don't have to create it in the future.

It is possible to replace models, All you have to do is add the model file with the matching name of the entity you want to replace the model of, to the correct namespace. e.g. if I want to replace the creeper I would add a creeper.json file to the minecraft/duclings/models folder.

There are a few limitations to this however. You have to make sure that all bones that get defined in the class (most of them are used for animations but the ones that are not used also have to be defined), are present inside of your json model. If this is not the case you will get a NoSuchElementException saying "Can't find part [partname]"

# Renderers

DucLib also provides some renderers to make your life a little bit easier.

## Type of renderers.

### AnimatableDucRenderer

DucLib has two renderers. First of all we have the `AnimatableDucRenderer`. As of right now it doesn't really do a lot, and you could easily use DucLib without ever touching it, HOWEVER I still do recommend using it for animated models, simply because of changes in the future, I don't know what and if anything will change, but there is a pretty good chance that it will have a use in the future and it would be a pain to change all the renderers when that happens.

### DucRenderer

The second one does actually have a use. It is the `DucRenderer`. What it does is it gives a easy default implementation for entities. Pretty much every vanilla renderer is really specific. The DucLib one can be used with all BaseDucModels! This means that are non living entities, but don't require fancy rendering, you can just use this renderer, and it'll render al the model's cubes!

## Registering the renderers.

Registering the renderers works the same as with any other renderer, you just register it inside of your `FMLClientSetupEvent`.

# Animations

One of the main appeals to DucLib is how easy it is to add cool animations. This is how you add them!

## Types of animations.

### Java Animations

There are two types of animations. First of all there is a way to add animations thru only code, you could technically make dynamic animations with this if you would want this. What you have to do for animations thru java code, is make your entity implement Animatable. Then implement the methods as follows:
- for `Animatable#getModelLocation` return null.
- for `Animatable#getAnimation` return a DucAnimation created thru DucAnimation.createWithJava.
- for `Animatable#getAnimations` return a lazy defined as: Lazy.of(() -> YOUR_MODEL_CLASS.createStateMap(getAnimation()));
- for `Animatable#getAnimationState` return getAnimations().get().get(animation); with any pre/suffixes to get the keys.

### Json Animations

For the json animations its really similar. You will also want to implement Animatable inside of your entity and the implement the methods as follows:
- for `Animatable#getModelLocation` return the resourcelocation of your model.
- for `Animatable#getAnimation` return a DucAnimation created thru DucAnimation.create(ANIMATIONLOCATION)
- for `Animatable#getAnimations` return a lazy defined as: Lazy.of(() -> YOUR_MODEL_CLASS.createStateMap(getAnimation()));
- for `Animatable#getAnimationState` return getAnimations().get().get("animation.ENTITYKEY." + animation); most of the time. Unless you always use a different suffix/prefix. in that case modify the method so it gets that from only the animation.

Then finally you add your animation file to `resources/assets/modid/duclings/animations` as ANIMATIONLOCATION.animation.json


