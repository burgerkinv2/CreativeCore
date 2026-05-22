# CreativeCore Sable compatibility note

This fork contains a small compile-time hook used by Sable compatibility code.

`BoxesVoxelShape` exposes its internal `ABB` list as Sable Companion
`BoundingBox3d` values through `sable$allBoxes()`. This lets Sable consume the
same box data without changing CreativeCore's normal voxel-shape behavior.

## Local dependency

The hook depends on Sable Companion at compile time only:

```gradle
def sableLibDir = file(findProperty("sableLibDir") ?: "libs")
compileOnly files("${sableLibDir}/sable-companion-common-1.21.1-1.6.0.jar")
```

The jar is not committed to this repository and is not bundled in CreativeCore.
Place this file in `libs` before building:

```text
sable-companion-common-1.21.1-1.6.0.jar
```

Or pass a local directory explicitly:

```powershell
.\gradlew.bat :CreativeCore:build -PsableLibDir=F:/path/to/libs
```
