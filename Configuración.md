##Configuracion de la aplicación.  

**1. Archivos de Configuración del Producto**

- Archivo config.properties:
Contiene parámetros de conexión a la base de datos, umbrales de alertas, etc.

properties
Copiar
Editar
db.url=jdbc:mysql://localhost:3306/inventario
db.user=jaz
db.password=zlliks001
alert.threshold.default=5

**2. Configuración de Requerimientos**
- Ajustar el archivo pom.xml (en caso de usar Maven) para incluir dependencias y plugins necesarios para el correcto funcionamiento en el equipo.
- Configurar las variables de entorno en el servidor o en la plataforma de nube para gestionar parámetros.