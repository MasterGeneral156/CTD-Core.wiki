## Forge 1.16+  
Include the Chivalry Engine Maven repo in your repositories block in `build.gradle`
```
repositories {
   maven {
      name = "MasterGeneral156"
      url = "https://chivalryengine.com/maven/"
   }
}
```
Add the following to your dependencies block in `build.gradle`, updating `forge-1.21.1-2.7.1` to your desired dep version.
```
dependencies {
   implementation fg.deobf('com.themastergeneral:ctd-core-forge-1.21.1-2.7.1')
}
```