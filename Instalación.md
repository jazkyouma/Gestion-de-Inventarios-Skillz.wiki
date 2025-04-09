## Manual de Instalación 

### Ambiente de Desarrollo
1. **Clonar el repositorio:**
   git clone https://github.com/jazkyouma/Gestion-de-Inventarios-Skillz.git
   
cd Gestion-de-Inventarios-Skillz

2. **Abrir el proyecto en IntelliJ IDEA:**

- Seleccionar File > Open y abrir el directorio del proyecto.

- Asegurarse de que IntelliJ IDEA detecte el JDK 17 y la configuración Maven (si se usa Maven).

3. **Instalar dependencias (si usas Maven):**

- mvn clean install

4. **Ejecución de Pruebas Manualmente**

Con Maven:
- mvn test

Desde IntelliJ IDEA:
- Hacer clic derecho sobre el directorio src/test/java y seleccionae Run 'All Tests'.

5. Implementación de la Solución en Producción

De forma local:
- Ejecutar el comando: mvn clean package
y desplegar el archivo .jar o .war resultante en el servidor de aplicaciones.

En la nube (Heroku):

- Configurar un proyecto en Heroku y conectar el repositorio GitHub.

- Asegurarse de tener un archivo Procfile para especificar cómo iniciar la aplicación.

- Configurar las variables de entorno necesarias (URL de base de datos, credenciales, etc.).

- Desplegar la aplicación desde el dashboard de Heroku o vía CLI: git push heroku main