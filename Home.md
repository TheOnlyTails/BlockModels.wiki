# Welcome to the BlockModels wiki!

BlockModels is a [Kotlin](https://kotl.in) wrapper and DSL for the block model creation system in [Minecraft](https://minecraft.net), using the [Minecraft Forge](https://github.com/MinecraftForge/MinecraftForge) mod loader.

## Setting up

It's simple! BlockModels is uploaded to the Maven Central Repository, and you can access it in your projects using the `mavenCentral()` method, like so:

_Don't forget to replace the VERSION key with this version_: [![Maven metadata URL](https://img.shields.io/maven-metadata/v?color=blue&label=maven%20central&logo=gradle&metadataUrl=https%3A%2F%2Fs01.oss.sonatype.org%2Fservice%2Flocal%2Frepositories%2Freleases%2Fcontent%2Fcom%2Ftheonlytails%2Fblockmodels%2Fmaven-metadata.xml&style=flat)](https://search.maven.org/artifact/com.theonlytails/blockmodels)

#### For Gradle/Groovy (`build.gradle`):
```groovy
repositories {
    mavenCentral()
}

dependencies {
    def blockModels = fg.deobf(project.dependencies.create(group: "com.theonlytails", name: "blockmodels", version: VERSION) {
	    transitive = false
    })
    
    implementation fg.deobf(blockModels)
}
```

#### Gradle/Kotlin
```kotlin
repositories {
    mavenCentral()
}

dependencies {
    val blockModels = project.dependencies.create(group = "com.theonlytails", name = "blockmodels", version = VERSION)
		.apply { isTransitive = false }

    implementation(project.the<DependencyManagementExtension>().deobf(blockModels))
}
```
The `isTransitive` property is added to make sure the library is imported correctly.


## Contributing to BlockModels

Before contributing, please read the [contribution guidelines](https://github.com/TheOnlyTails/BlockModels/blob/main/CONTRIBUTING.md) carefully and follow the steps in them one-by-one. (Note: A full list of the triage team members can be found [here](https://github.com/TheOnlyTails/BlockModels/wiki/Triage-Team))