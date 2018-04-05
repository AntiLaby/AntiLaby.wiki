## Compiling AntiLaby yourself
Compiling AntiLaby is easy, as it uses Gradle. If you have worked with Gradle before, you likely know most of the steps.

*Notice:* On Windows, whereever the guide says "./gradlew", you run "./gradle.bat".<br>
**IMPORTANT:** If you already have gradle installed, make sure its at least gradle 4.3, as the maven-publish plugin won't work with older versions.

### 1. Clone or download the source code:
For cloning this repository, you will have to use a git client. Simply run "git clone https://github.com/AntiLaby/AntiLaby.git YourFolder" where YourFolder is the destination folder
Downloading is as easy as pressing the Clone or download button.

### 2. Making your changes to the source code:
*This step is optional.* If you want to test AL on a lokal server, just run ./gradlew copyToServer -DserverDir="path/to/testserver". The path can, but not has to and with a trailing slash.<br>
**IMPORTANT:** The server dir is not the "plugins/" folder but the folder your server jar is in.

### 3. Building
In your shell, type "./gradlew build" to build your jar, "./gradlew sourcesJar" to get a source jar, or "./gradlew javadocJar" to obtain a javadoc jar.

### 4. Publishing
*This step is optional.* In your shell, type "./gradlew publish Dmaven=protocol://your.domain/path/to/maven/". The maven path **HAS** to end with a trailing slash