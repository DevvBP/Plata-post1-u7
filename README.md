# Tareas API

API REST para gestión de tareas desarrollada con Spring Boot 3, JPA e H2. Permite crear, consultar, actualizar el estado y eliminar tareas, con validación de datos y manejo centralizado de errores.

## Arquitectura

El proyecto sigue una arquitectura en 4 capas bien definidas:

```
src/main/java/com/example/tareas/
├── domain/
│   ├── model/
│   │   ├── Tarea.java          (Entidad JPA)
│   │   └── EstadoTarea.java    (Enum: PENDIENTE, EN_PROGRESO, COMPLETADA)
│   └── TareaNotFoundException.java
├── repository/
│   └── TareaRepository.java    (Extiende JpaRepository)
├── service/
│   └── TareaService.java       (Lógica de negocio)
├── controller/
│   ├── TareaController.java    (Endpoints REST)
│   └── GlobalExceptionHandler.java
└── TareasApplication.java
```

### Capa de Dominio
Contiene la entidad `Tarea` con sus atributos (`id`, `titulo`, `descripcion`, `estado`) y el enum `EstadoTarea`. También define `TareaNotFoundException` para representar el error de recurso no encontrado.

### Capa de Repositorio
`TareaRepository` extiende `JpaRepository<Tarea, Long>` y expone métodos de búsqueda por estado y por título (case-insensitive), sin necesidad de escribir queries manuales.

### Capa de Servicio
`TareaService` centraliza la lógica de negocio: garantiza que toda tarea nueva inicie en estado `PENDIENTE`, valida la existencia antes de modificar o eliminar, y delega la persistencia al repositorio.

### Capa de Presentación
`TareaController` expone los endpoints REST bajo `/api/tareas`. `GlobalExceptionHandler` intercepta excepciones y devuelve respuestas estructuradas con el código HTTP correcto (404, 400).

## Tecnologías

| Dependencia | Versión |
|---|---|
| Java | 17 |
| Spring Boot | 3.4.4 |
| Spring Data JPA | (incluida en Spring Boot) |
| Spring Validation | (incluida en Spring Boot) |
| H2 Database | (runtime) |
| Maven | 3.9.x |

## Endpoints

| Método | Ruta | Descripción | Status |
|---|---|---|---|
| GET | `/api/tareas` | Lista todas las tareas | 200 |
| GET | `/api/tareas/{id}` | Busca tarea por ID | 200 / 404 |
| POST | `/api/tareas` | Crea nueva tarea | 201 |
| PATCH | `/api/tareas/{id}/estado` | Cambia estado de la tarea | 200 |
| DELETE | `/api/tareas/{id}` | Elimina una tarea | 204 |

## Cómo ejecutar

**Requisitos:** JDK 17+, Maven 3.8+

```bash
# Clonar el repositorio
git clone https://github.com/DevvBP/Plata-post1-u7.git
cd Plata-post1-u7/tareas-api

# Compilar
mvn clean package -DskipTests

# Ejecutar
mvn spring-boot:run
```

La aplicación inicia en `http://localhost:8080`.

Consola H2 disponible en `http://localhost:8080/h2-console` con los datos:
- JDBC URL: `jdbc:h2:mem:tareas_db`
- User: `sa`
- Password: *(vacío)*

## Ejemplos de uso

```bash
# Crear tarea
curl -X POST http://localhost:8080/api/tareas \
  -H "Content-Type: application/json" \
  -d '{"titulo":"Revisar documentación","descripcion":"Leer los requisitos del sprint"}'

# Listar tareas
curl http://localhost:8080/api/tareas

# Cambiar estado
curl -X PATCH "http://localhost:8080/api/tareas/1/estado?estado=EN_PROGRESO"

# Eliminar tarea
curl -X DELETE http://localhost:8080/api/tareas/1
```

## Manejo de errores

- **400 Bad Request:** cuando el campo `titulo` está vacío o ausente.
- **404 Not Found:** cuando el `id` solicitado no existe en la base de datos.

## Evidencias

Las capturas de las pruebas realizadas sobre los endpoints se encuentran en la carpeta [`/docs`](./docs), junto con el archivo `evidencia_endpoints.txt` que contiene la salida completa de los comandos curl ejecutados durante las pruebas.
