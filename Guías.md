**Configuración y ejecución**

Clona el repositorio:
git clone https://github.com/angel666x/Evidencia-Final.git
cd Evidencia-Final

Asegúrate de tener Java 8 o superior instalado:
java -version

Compila el proyecto:
javac -d out src/*.java

Ejecuta el programa:
java -cp out main

Crear un FAT JAR ejecutable
Desde IntelliJ IDEA:
Ve a File > Project Structure > Artifacts.
Crea un nuevo artifact de tipo JAR > From modules with dependencies.
Asegúrate de marcar “Include in project build”.
Como clase principal (main class), selecciona main.

Compila el artifact:
Build > Build Artifacts > Build.

El JAR generado estará en:
/out/artifacts/Administracion de citas/Administracion de citas.jar

Ejecuta el JAR:
java -jar Administracion de citas.jar
