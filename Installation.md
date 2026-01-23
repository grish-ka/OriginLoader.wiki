First you need to install the dependencies: <br>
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
then clone the repository and run `./gradlew clean build run `

**Next you should see** [**usage**](Usage)