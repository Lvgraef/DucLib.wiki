# Setup

How to setup DucLib.

## Installation

### Adding the maven repo

Using DucLib is pretty straight forward.
First of all you will want to add the maven repository to your build.gradle file.

Make sure you add this to the repositories section in your build.gradle, make sure it isn't the buildscript one!
```
maven {
    url = "https://maven.matyrobbrt.com/releases"
}
```
The maven is hosted by a friend of mine! [Matyrobbrt](https://matyrobbrt.com/), go check him out.

### Adding the dependency

You will also have to add DucLib to your dependencies.

Add the following line to your dependencies section in your build.gradle, again making sure it isn't inside of your buildscript.

```
implementation fg.deobf("io.github.itskillerluc.duclib:duclib-1.19.3:VERSION_HERE")
```

**IMPORTANT**
Due to some weird bug with forgegradle you will have to do it a bit differently if you use mojmaps (parchment also falls under this), if you want to have sources (highly recommended).

```
compileOnly "io.github.itskillerluc.duclib:duclib-1.19.3:1.0"
runtimeOnly fg.deobf("io.github.itskillerluc.duclib:duclib-1.19.3:1.0")
```
using this instead should fix it. This page will be updated if anything changes. If you use yarn you'll just be out of luck for the sources, just do it the normal way I guess. sorry!

### Adding the dependency to your mods.toml

Finally I strongly recommend, although technically not required, to add DucLib as a dependency in your mods.toml, this makes sure that the player actually has DucLib installed when using your mod.

Add the following to your mods.toml file:
```
[[dependencies.modid]]
    modId="duclib"
    mandatory=true
    versionRange="[1.0,)"
    ordering="NONE"
    side="BOTH"
```
### Mixins

If your project is using mixins you might have to add a few lines to make sure the mixins don't get confused.

Add the following to the runs section inside the minecraft section of your build.gradle file:

```
property 'mixin.env.remapRefMap', 'true'
property 'mixin.env.refMapRemappingFile',"${buildDir}/createSrgToMcp/output.srg"
```

You have now succesfully set up DucLib!! Congratulations 🎉🎉 