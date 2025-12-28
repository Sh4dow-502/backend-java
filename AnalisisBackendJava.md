### 1. Las herramientas que voy a usar

- **Java (el lenguaje):** Es el idioma en el que escribiré el código.
- **Spring Boot (el marco):** Es como el "kit de construcción" que ya trae todo listo para API.
- **Maven (el organizador):** Es el que se encarga de descargar las librerías que necesito, como si fuera el `npm` de Node.js.

---

### 2. Estructura del proyecto

- **El Modelo:** Una clase que solo dice qué datos tiene un Alumno (nombre, apellido, etc.).
- El Servicio: Una clase en donde va toda la logica de negocio
- **El Repositorio:** La parte que habla con PostgreSQL (hace los `SELECT` y `INSERT`).
- **El Controlador:** El que recibe las peticiones de la URL (como `/alumnos`) y responde.

---

### 3. Lógica

1. **Conectarse a la base:** Usar la misma clave y la misma base de datos (`escuela`).
2. **No repetir teléfonos:** Antes de guardar a alguien, el programa debe revisar si ese teléfono ya existe. Si existe, debe avisar con un error.
3. **Permitir visitas:** Configurar algo llamado **CORS**, que es básicamente darle permiso a mi página web para que pueda hablar con este nuevo servidor Java.

---

### 4. Dependencias - Maven

- **Spring Web:** Para que mi Java sepa qué es una URL y un JSON.
- **PostgreSQL:** Para que Java entienda el idioma de mi base de datos.
- **JPA:** Para manejar la base de datos por medio de Objectos o Clases

