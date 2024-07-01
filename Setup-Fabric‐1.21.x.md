# Adding TipsyLib as a dependency

Add this to your `build.gradle`
```
repositories {
    maven { url "https://www.cursemaven.com" }
}
```
```
dependencies {
modImplementation "curse.maven:tipsylib-${tipsylib_version}"
}
```
# Versions 
A list of TipsyLib versions can be [found here](https://www.curseforge.com/minecraft/mc-mods/tipsylib/files/all?page=1&pageSize=20) The version properties can be set in gradle.properties.

Here is an example of the properties being set for v1.0.1 in gradle.properties
```
tipsylib_version=880879:5253649
tipsylib_version_range=[1.0.1,)
```