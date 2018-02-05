# API  
If you want to register an item to a value, but IMC doesn't give you enough control, try using the API.  
## build.gradle  
To start, modify the build.gradle file, and add these lines (not in buildscript)
```
repositories {
  maven {
    jcenter()
    url = "https://jitpack.io"
  }
}

dependencies {
  deobfProvided "com.github.IrresoluteArkia.craftmatter:api:{version}"
  runtime "com.github.IrresoluteArkia.craftmatter:main:{version}"
}
```
replace {version} with one of the release names [here](https://github.com/IrresoluteArkia/craftmatter/releases).  
## CMPlugin  
To use the API, make a new class, and give it the annotation `@CMPlugin`  
Make sure the class also implements `IModPlugin`  
### Examples
Here's a list of example plugins that may be useful:
* [Mores](https://github.com/IrresoluteArkia/mores/blob/master/src/main/java/com/irar/mores/craftmatter/CraftMatterPlugin.java)