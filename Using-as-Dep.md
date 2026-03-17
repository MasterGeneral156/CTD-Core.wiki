Include MasterGeneral156's Maven Repo in the `repostiories` of  your `build.gradle`
```
repositories {
    maven {
        name = "MasterGeneral156 - Public"
        url = "https://694272r.chickenkiller.com/mcmodsrepo/"
    }
}
```
In your `dependencies` block, add the following line (substituting `neo` for either `neo` or `forge` modloaders)
```
implementation("com.themastergeneral.ctdcore:ctd-core-neo:${project.property('ctd_core_ver')}")
```
Add the following to your `gradle.properties` replacing `1.21.1-2.7.1b` with a valid build on the maven.
```
ctd_core_ver=1.21.1-2.7.1b
```

_You can view available Maven builds [here](https://694272r.chickenkiller.com/mcmodsrepo/com/themastergeneral/ctdcore/)._