# EvalApp - Microservicio

Microservicio del grupo 12 para el ramo Desarrollo de Aplicaciones Móviles. Guarda los alumnos, las rúbricas y las evaluaciones de la app EvalApp.

Integrantes:
- Ian Villalobos
- George Castillo

App: https://github.com/mochaviruss/EvalApp_Grupo12

Está hecho en Kotlin con Spring Boot y la base de datos está en la nube en Neon (PostgreSQL), así se puede usar desde cualquier lugar y no solo en el computador. La primera vez crea 8 alumnos, 3 rúbricas y 4 evaluaciones de prueba. Todos los datos son de prueba.

## Conectar con Neon

La clave de Neon no se sube a GitHub. Para conectarse:

1. Copiar el archivo `neon.properties.example` y llamarlo `neon.properties` (en la misma carpeta que `build.gradle.kts`).
2. En Neon, en Connect, copiar el host, el usuario y la clave y ponerlos en `neon.properties`:

```
spring.datasource.url=jdbc:postgresql://HOST-DE-NEON/neondb?sslmode=require
spring.datasource.username=neondb_owner
spring.datasource.password=LA-CLAVE
```

`neon.properties` está en el `.gitignore`. Si el archivo no existe, el microservicio usa una base H2 local en la carpeta `datos` (sirve para probar sin internet).

Las tablas se crean solas en Neon (`spring.jpa.hibernate.ddl-auto=update`) y se pueden ver en Neon > Tables.

Endpoints (en el computador es http://localhost:8080 y desde el emulador http://10.0.2.2:8080):
- /api/alumnos
- /api/rubricas
- /api/evaluaciones

Cada uno tiene GET para listar, GET /{id}, POST para crear, PUT /{id} para editar y DELETE /{id} para eliminar.

Para probarlo hay que abrir la carpeta en Android Studio, esperar que cargue y en la terminal escribir `.\gradlew bootRun`. Si avisa que la versión de Java no es compatible, aceptar la opción que propone para usar JDK 21. Cuando salga "Tomcat started on port 8080" se puede abrir http://localhost:8080/api/alumnos en el navegador.

Con Neon, los datos se ven en la página de Neon, en Tables. Si se está usando H2 local se ven en http://localhost:8080/h2-console (JDBC URL `jdbc:h2:file:./datos/evalapp`, usuario `sa`, sin clave).

Pruebas unitarias: clic derecho en `src/test/kotlin` > Run 'Tests in ...'. Prueban los Service y el Repository se simula con MockK.
