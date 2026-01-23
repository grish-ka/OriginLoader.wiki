<p align="center">
  <img src="https://img.shields.io/github/actions/workflow/status/grish-ka/OriginLoader/gradle.yml?logo=github">
  <img src="https://img.shields.io/badge/Java-17-orange?logo=openjdk">
  <img src="https://img.shields.io/badge/Gradle-8.5-blue?logo=gradle">
</p>

Welcome to **OriginLoader** wiki! <br>
**OriginLoader** is a **Minecraft rd-13221** mod loader.
This wiki covers basic installation, modding and usage.
# Contents
* [Installation](Installation)
* [Usage](Usage)
  * [Installing Mods](Usage)
  * [running](Usage)
* [Dev Guide](Dev_Guide)
# Requirements
**Java 17** <br>
**Gradle 8.5** <br>
**Lwjgl2\*** <br>
**\*** Find it if it is non-linux arm64
otherwise run the `arm64libs.sh`
file or run in the root:
```bash
mkdir -p src/lib
curl -L -o src/lib/lwjgl.jar https://repo1.maven.org/maven2/org/lwjgl/lwjgl/lwjgl/2.9.3/lwjgl-2.9.3.jar
curl -L -o src/lib/lwjgl_util.jar https://repo1.maven.org/maven2/org/lwjgl/lwjgl/lwjgl_util/2.9.3/lwjgl_util-2.9.3.jar 
```