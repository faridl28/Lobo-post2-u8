# Lobo-post2-u8

**Programación Web — Unidad 8: Persistencia con JPA/Hibernate**  
**Post-Contenido 2 — Relación @ManyToMany**  
Ingeniería de Sistemas · Universidad Francisco de Paula Santander · 2026

---

## Objetivo

Implementar una relación `@ManyToMany` bidireccional entre las entidades `Curso` y `Estudiante`
usando Spring Data JPA, configurar la tabla de unión con `@JoinTable`, gestionar la relación con
métodos helper en las entidades, y resolver el problema N+1 con `JOIN FETCH` en el repositorio.

---

## Estructura del proyecto

```
src/main/java/com/universidad/estudiantes/
├── controller/
│   ├── CursoController.java
│   └── EstudianteController.java
├── model/
│   ├── Curso.java           ← lado propietario (@JoinTable)
│   └── Estudiante.java      ← lado inverso (mappedBy)
├── repository/
│   ├── CursoRepository.java      ← JOIN FETCH (evita N+1)
│   └── EstudianteRepository.java
├── service/
│   ├── CursoService.java
│   └── EstudianteService.java
└── EstudiantesApplication.java

src/main/resources/
├── templates/
│   ├── cursos/
│   │   ├── lista.html
│   │   ├── formulario.html
│   │   └── inscribir.html
│   └── estudiantes/
│       ├── lista.html
│       ├── formulario.html
│       └── confirmar-eliminar.html
├── static/css/styles.css
└── application.properties
```

---

## Diagrama ER — Relación @ManyToMany

```
+------------------+          +---------------------+          +------------------+
|     cursos       |          |  curso_estudiante   |          |   estudiantes    |
+------------------+          +---------------------+          +------------------+
| PK id (BIGINT)   |<---+     | FK curso_id (BIGINT)|     +--->| PK id (BIGINT)   |
| nombre (VARCHAR) |    +-----| FK estudia_id(BIGINT|-----+    | nombre (VARCHAR) |
| creditos (INT)   |          +---------------------+          | apellido(VARCHAR)|
+------------------+                                           | email (VARCHAR)  |
                                                               +------------------+

Cardinalidad: Un Curso tiene muchos Estudiantes
              Un Estudiante está en muchos Cursos
              Hibernate genera la tabla "curso_estudiante" automáticamente
```

### Configuración JPA

| Aspecto | Valor |
|---------|-------|
| Lado propietario | `Curso` (define `@JoinTable`) |
| Lado inverso | `Estudiante` (`mappedBy = "estudiantes"`) |
| Tabla de unión | `curso_estudiante` |
| Columnas de unión | `curso_id`, `estudiante_id` |
| Fetch | `LEFT JOIN FETCH` en CursoRepository (evita N+1) |

---

## Configuración y ejecución

### Prerrequisitos

- Java 17+
- Maven 3.8+
- MySQL 8+ con la base de datos `estudiantes_db` creada

### 1. Crear la base de datos

```sql
CREATE DATABASE IF NOT EXISTS estudiantes_db
  CHARACTER SET utf8mb4
  COLLATE utf8mb4_unicode_ci;
```

### 2. Configurar credenciales

Editar `src/main/resources/application.properties`:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/estudiantes_db?useSSL=false&serverTimezone=UTC
spring.datasource.username=root
spring.datasource.password=TU_PASSWORD
server.port=8081
```

### 3. Ejecutar el proyecto

```bash
./mvnw spring-boot:run
```

La aplicación queda disponible en: **http://localhost:8081**

### 4. Verificar tablas generadas (MySQL)

```sql
USE estudiantes_db;
SHOW TABLES;
-- Esperado: cursos, estudiantes, curso_estudiante

DESCRIBE curso_estudiante;
-- +----------------+--------+------+-----+
-- | Field          | Type   | Null | Key |
-- +----------------+--------+------+-----+
-- | curso_id       | bigint | NO   | MUL |
-- | estudiante_id  | bigint | NO   | MUL |
-- +----------------+--------+------+-----+

SELECT * FROM curso_estudiante;
-- Muestra las inscripciones activas
```

---

## Capturas de pantalla

<img width="921" height="778" alt="image" src="https://github.com/user-attachments/assets/67117082-63c2-4cc4-b77d-7e508d39b040" />
<img width="921" height="383" alt="image" src="https://github.com/user-attachments/assets/46da03f0-2385-4392-8dcc-f38b8ce784b8" />
<img width="1036" height="582" alt="image" src="https://github.com/user-attachments/assets/039c796e-cf9a-4666-b3f9-5d529d1b7b80" />
<img width="1022" height="574" alt="image" src="https://github.com/user-attachments/assets/45e60868-b884-43ec-8d8e-06ad2c3ac751" />
<img width="995" height="559" alt="image" src="https://github.com/user-attachments/assets/f47b6460-5eca-4202-afba-97bafab5e8ac" />


## Endpoints disponibles

| Método | URL | Descripción |
|--------|-----|-------------|
| GET | `/cursos` | Lista todos los cursos con conteo de inscritos |
| GET | `/cursos/nuevo` | Formulario para crear curso |
| POST | `/cursos/guardar` | Guarda un nuevo curso |
| GET | `/cursos/{id}/inscribir` | Formulario de inscripción |
| POST | `/cursos/{cId}/inscribir/{eId}` | Inscribe un estudiante en un curso |
| POST | `/cursos/{cId}/desinscribir/{eId}` | Desvincula estudiante del curso |
| POST | `/cursos/{id}/eliminar` | Elimina un curso |
| GET | `/estudiantes` | Lista todos los estudiantes |
| GET | `/estudiantes/nuevo` | Formulario nuevo estudiante |
| POST | `/estudiantes/guardar` | Guarda/actualiza estudiante |
| GET | `/estudiantes/{id}/editar` | Formulario edición |
| GET | `/estudiantes/{id}/eliminar` | Confirmar eliminación |
| POST | `/estudiantes/{id}/eliminar` | Elimina estudiante |

---

## Decisiones de implementación

**Helper methods en la entidad propietaria:**
```java
public void agregarEstudiante(Estudiante e) {
    this.estudiantes.add(e);
    e.getCursos().add(this);   // sincroniza ambos lados en memoria
}
```
Sin estos métodos, el lado inverso (`Estudiante.cursos`) quedaría desincronizado hasta el próximo
ciclo de persistencia, produciendo datos incorrectos dentro de la misma transacción.

**JOIN FETCH para evitar N+1:**
```java
@Query("SELECT c FROM Curso c LEFT JOIN FETCH c.estudiantes")
List<Curso> findAllConEstudiantes();
```
Sin `JOIN FETCH`, cargar 10 cursos con sus estudiantes generaría 1 + 10 = 11 consultas SQL.
Con `JOIN FETCH` se realiza solo 1 consulta con un JOIN, lo que mejora el rendimiento.

---

## Checkpoints verificados

- [x] **Checkpoint 1:** Hibernate genera `cursos` y `curso_estudiante` al iniciar.
  `DESCRIBE curso_estudiante` muestra `curso_id` y `estudiante_id` con FK.
- [x] **Checkpoint 2:** Se crearon 3+ cursos y se inscribieron 2+ estudiantes por curso.
  `SELECT * FROM curso_estudiante` muestra las filas de inscripción.
- [x] **Checkpoint 3:** Al desinscribir, la fila desaparece de `curso_estudiante`
  pero el estudiante permanece en `estudiantes`. El log SQL confirma uso de JOIN (no N+1).

---

## Historial de commits

```
commit 1 — feat: agregar entidad Curso con @ManyToMany y @JoinTable
commit 2 — feat: configurar relacion bidireccional y helper methods en Estudiante
commit 3 — feat: agregar CursoController, CursoService y vistas inscripcion
```

---

*Farid Lobo — faridl28 — UFPS 2026*
