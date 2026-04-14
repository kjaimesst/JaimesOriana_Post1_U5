    Gestión de Tareas

Aplicación web desarrollada en Java utilizando Servlets, JSP y Apache Tomcat. Permite gestionar tareas de manera sencilla.

## Tecnologías utilizadas

* Java 17
* Maven
* Apache Tomcat 10
* JSP
* Servlets (Jakarta EE)

## Estructura del proyecto

* `src/main/java` → lógica de la aplicación
* `src/main/webapp` → vistas (JSP)
* `pom.xml` → configuración de Maven

## Cómo ejecutar el proyecto

1. Empaquetar la aplicación:

   ```
   mvnw.cmd clean package
   ```

2. Copiar el archivo `.war` generado en la carpeta `webapps` de Tomcat.

3. Iniciar el servidor Tomcat:

   ```
   catalina.bat run
   ```

4. Abrir en el navegador:

   ```
   http://localhost:8080/JaimesOriana_Post1_U5-1.0-SNAPSHOT/tareas
   ```

## Funcionalidades

* Crear tareas
* Listar tareas
* Eliminar tareas


##  Capturas del sistema

Pantalla principal

![Pantalla principal](img/img-principal.png)

Agregar tarea

![Agregar tarea](img/img-nuevatarea.png)


## Autor

Oriana Jaimes

Est. ingenieria de sistemas

