There are various ways the library can be included into the project. They have different pros and cons and sorted by the convenience.

### A. Maven dependency
The library's stable releases are available through maven central repo.

Add it in your root `build.gradle` at the end of repositories:
```gradle
allprojects {
    repositories {
        mavenCentral()
    }
}
```

Add the dependency:
```gradle
dependencies {
    implementation 'com.crashinvaders.vfx:gdx-vfx-core:0.4.0'
    implementation 'com.crashinvaders.vfx:gdx-vfx-effects:0.4.0'
}
```

Add the dependency:
```gradle
dependencies {
    // ...
    implementation 'com.github.crashinvaders.gdx-vfx:core:0.2'
    implementation 'com.github.crashinvaders.gdx-vfx:effects:0.2'
}
```
	
### B. Local JAR artifacts
Download JAR artifacts from [releases page](https://github.com/crashinvaders/gdx-vfx/releases) and attach them to the project.
Put the downloaded `gdx-vfx-core.jar` and `gdx-vfx-effects.jar` into `/core/libs` dir and add them as dependencies.

_/core/build.gradle_:
```gradle
dependencies {
    // ...
    compile fileTree(dir: 'libs', include: ['*.jar'])
}
```

### C. Local maven archetype (useful for local build/testing)

1. Clone the repository into a local directory.
```
git clone https://github.com/crashinvaders/gdx-vfx.git
```
2. Install local maven archetype using gradle task (maven should be installed on the system and added to the PATH).
```
./gradlew gdx-vfx:core:install gdx-vfx:effects:install gdx-vfx:gwt:install
```
3. Include the library from a local maven repository.

_/core/build.gradle_:
```gradle
repositories {
    // ...
    mavenLocal()
}

dependencies {
    // ...
    implementation "com.crashinvaders.vfx:gdx-vfx-core:0.+"
    implementation "com.crashinvaders.vfx:gdx-vfx-effects:0.+"
}
```
</details>