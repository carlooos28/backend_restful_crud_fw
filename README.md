# Producto API

API REST desarrollada con Spring Boot para la gestión de productos. El proyecto implementa operaciones CRUD sobre la entidad `Producto`, usa PostgreSQL como base de datos, documenta los servicios con Swagger/OpenAPI y puede ejecutarse localmente con Docker Compose.

## Objetivo

Construir una aplicación backend que permita:

- Crear productos.
- Consultar uno o varios productos.
- Actualizar productos existentes.
- Eliminar productos.
- Probar y documentar los endpoints REST de forma visual con Swagger.

## Tecnologías utilizadas

- Java 17
- Spring Boot 3
- Spring Web
- Spring Data JPA
- Hibernate
- PostgreSQL
- Swagger / OpenAPI
- Maven
- Docker
- Docker Compose

## Estructura general

La aplicación está organizada por capas:

- `controller`: expone los endpoints REST.
- `service`: contiene la lógica de negocio.
- `repository`: acceso a datos con JPA.
- `entity`: entidad `Producto`.
- `dto`: objetos de entrada y salida.
- `exception`: manejo global de errores.
- `config`: configuración de base de datos y OpenAPI.

## Base de datos

La aplicación usa PostgreSQL ejecutándose en Docker como base de datos principal.

### Configuración actual

- Motor: PostgreSQL 16
- Servicio Docker: `postgres`
- Contenedor: `producto-api-postgres`
- Base de datos: `productos_db`
- Usuario: `postgres`
- Contraseña: `postgres`
- Puerto interno del contenedor: `5432`
- Puerto publicado en el host: `5433`
- Volumen persistente: `postgres_data`

### Cómo se conecta la aplicación

Dentro de Docker, la API no se conecta a `localhost`, sino al servicio `postgres` de la red interna:

```text
jdbc:postgresql://postgres:5432/productos_db
```

Cuando accedes desde tu máquina, PostgreSQL queda expuesto en:

```text
Host: localhost
Puerto: 5433
Base de datos: productos_db
Usuario: postgres
Contraseña: postgres
```

### Persistencia de datos

Los datos no se guardan dentro del contenedor de forma temporal, sino en el volumen `postgres_data`. Esto permite que la información permanezca disponible aunque el contenedor se reinicie.

### Creación de tablas

La aplicación usa Hibernate con:

```yaml
spring.jpa.hibernate.ddl-auto: update
```

Esto permite que Spring Boot cree o actualice automáticamente la tabla `productos` al iniciar la aplicación.

### Variables que puedes cambiar

Si necesitas personalizar la configuración, puedes sobrescribir estas variables al levantar Docker:

- `DB_NAME`
- `DB_USER`
- `DB_PASSWORD`
- `DB_PORT`
- `POSTGRES_HOST_PORT`
- `API_HOST_PORT`

### Acceso rápido a PostgreSQL

Si deseas entrar al contenedor y revisar la base de datos manualmente, puedes usar:

```bash
docker exec -it producto-api-postgres psql -U postgres -d productos_db
```

## Cómo ejecutar el proyecto

Ubícate en la carpeta del proyecto:

```bash
cd producto-api
```

Levanta la aplicación y la base de datos:

```bash
docker-compose up --build
```

Si tu instalación de Docker usa el formato nuevo, el comando equivalente es:

```bash
docker compose up --build
```

La configuración detallada de PostgreSQL se encuentra en la sección [Base de datos](#base-de-datos).

URLs importantes:

- API base: [http://localhost:8081](http://localhost:8081)
- Swagger UI: [http://localhost:8081/swagger-ui/index.html](http://localhost:8081/swagger-ui/index.html)
- Health check: [http://localhost:8081/api/health](http://localhost:8081/api/health)

## Endpoints principales

- `POST /api/productos`: crear producto.
- `GET /api/productos`: listar productos.
- `GET /api/productos/{id}`: consultar producto por id.
- `PUT /api/productos/{id}`: actualizar producto.
- `DELETE /api/productos/{id}`: eliminar producto.
- `GET /api/health`: verificar estado de la API.

Ejemplo para crear o actualizar un producto:

```json
{
  "nombre": "Teclado mecánico",
  "descripcion": "Teclado RGB para programación",
  "precio": 180000
}
```

## Entrega solicitada

Además del código fuente, se debe entregar un video explicativo de máximo 15 minutos. En ese video se debe mostrar y explicar claramente lo siguiente:

### 1. Construcción de la aplicación

Se debe mostrar y narrar el paso a paso de cómo fue construida la aplicación, por ejemplo:

- Creación del proyecto con Spring Boot.
- Configuración de dependencias en `pom.xml`.
- Creación de la entidad `Producto`.
- Implementación de `repository`, `service` y `controller`.
- Configuración de la conexión a PostgreSQL.
- Configuración de Swagger/OpenAPI.
- Configuración de Docker y Docker Compose.

La recomendación es explicar cada capa brevemente y mostrar cómo se conectan entre sí.

### 2. Funcionamiento de los servicios REST (CRUD)

Se debe demostrar el funcionamiento de los servicios REST usando Swagger, Postman o Insomnia. La evidencia mínima esperada es:

- Crear un producto.
- Listar todos los productos.
- Consultar un producto por su `id`.
- Actualizar un producto.
- Eliminar un producto.

Para esta demostración se puede usar Swagger en:

[http://localhost:8081/swagger-ui/index.html](http://localhost:8081/swagger-ui/index.html)

También es recomendable mostrar el endpoint de salud:

- `GET /api/health`

### 3. Subida del código a GitHub

En el video también se deben mostrar las operaciones básicas para publicar el proyecto en GitHub. Un flujo sugerido es el siguiente:

```bash
git init
git add .
git commit -m "Primer commit del proyecto producto-api"
git branch -M main
git remote add origin <URL_DEL_REPOSITORIO_GITHUB>
git push -u origin main
```

Si el repositorio ya existe en GitHub, basta con mostrar el proceso real utilizado para subir los cambios.

### 4. URL del repositorio y código fuente alojado

Finalmente, en el video se debe mostrar:

- La URL del repositorio en GitHub.
- El contenido del repositorio publicado.
- El código fuente alojado.

Cuando el repositorio esté creado, reemplaza este marcador por la URL real:

```text
<URL_DEL_REPOSITORIO_GITHUB>
```
