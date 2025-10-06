## Forge 1.16+  
Include the Chivalry Engine Maven repo in your repositories block in `build.gradle`
```
repositories {
   maven {
      name = "MasterGeneral156"
      url = "http://206.130.120.126/mcmodsrepo/"
   }
}
```
Add the following to your dependencies block in `build.gradle`, updating `forge-1.21.1-2.7.1` to your desired CTD Core version. Note: A general rule of thumb is, whatever follows `ctd-core-` is the version number.
```
dependencies {
   implementation fg.deobf('com.themastergeneral:ctd-core:forge-1.21.1-2.7.1')
}
```