# Spring_Servidor_Proyecto

## Despliegue en Render con Docker

El `Dockerfile` compila el backend y empaqueta la aplicación en una imagen Java 21. En Render, crea un **Web Service** conectado al repositorio, selecciona **Docker** como entorno y deja `Dockerfile` como ruta del archivo. Render construirá la imagen y asignará automáticamente el puerto mediante `PORT`.

El build primero descarga las dependencias definidas en `pom.xml` y después copia el código de `src`. Así Docker puede reutilizar la capa de dependencias cuando cambies el código, y el contexto excluye `.env`, `target`, `.git` y archivos del IDE. Los nuevos archivos bajo `src` y las dependencias añadidas a `pom.xml` se incluirán en el siguiente build.

```bash
docker build -t quien-hizo-que .
```

En **Environment** del servicio de Render, configura estas variables con los datos de tu base de datos PostgreSQL (usa el host interno de Render) y una clave Base64 válida para JWT:

| Variable | Valor |
| --- | --- |
| `POSTGRES_HOST` | Host interno de PostgreSQL |
| `POSTGRES_PORT` | Puerto de PostgreSQL |
| `POSTGRES_DB` | Nombre de la base de datos |
| `POSTGRES_USER` | Usuario de la base de datos |
| `POSTGRES_PASSWORD` | Contraseña de la base de datos |
| `JWT_SECRET_BASE64` | Secreto JWT codificado en Base64 |

La aplicación sigue admitiendo `.env` para desarrollo local. No se copia a la imagen: `.env` suele contener credenciales, y Render proporciona la misma configuración como variables de entorno al contenedor. Para probar localmente con Docker, puedes pasar el archivo al iniciar el contenedor:

```bash
docker run --rm --env-file .env -e POSTGRES_HOST=host.docker.internal -p 8080:8080 quien-hizo-que
```

La base de datos debe aceptar conexiones desde el contenedor. En Linux, si PostgreSQL está en el host, añade `--add-host=host.docker.internal:host-gateway` al comando local.