# Pruebas con Testcontainers (PostgreSQL)

**Archivo:** `RegistryRepositoryPostgresIT.java` — 5 pruebas escritas (actualmente bloqueadas en el entorno de desarrollo, ver [Defecto 02](#defecto-02)).

## Propósito

H2 no es PostgreSQL: difiere en dialecto SQL, tipos y en el plegado de mayúsculas/minúsculas de los identificadores. Testcontainers levanta un PostgreSQL real en Docker desde la propia prueba para detectar justo esas divergencias.

## Divergencia real documentada

Con el mismo `CREATE TABLE`, la consulta `SELECT "name" FROM registry`:

| Motor | Resultado |
|-------|-----------|
| H2 | Falla: `Columna "name" no encontrada` (pliega a mayúsculas → `NAME`) |
| PostgreSQL | Funciona (pliega a minúsculas → `name`) |

Esto se comprueba en `shouldResolveQuotedLowercaseIdentifier()`.

## Defecto 02: entorno bloquea la ejecución

Las 5 pruebas están completas y bien diseñadas (contenedor `static`, `@EnabledIf` en vez de `assumeTrue`), pero en este entorno Windows con Docker Desktop 29.7.2, la librería `docker-java` (usada internamente por Testcontainers) falla con: 

BadRequestException: Status 400: client version 1.32 is too old.
Minimum supported API version is 1.40


Se descartaron como causa: el contexto de Docker (correcto), el transporte (falla igual por `npipe` y `tcp://`), y la versión de Testcontainers (persiste en 1.19.8, 1.20.4, 1.20.6). Es una incompatibilidad de la librería con versiones recientes de Docker Engine, fuera del control del código de la aplicación. Ver `defectos.md` para el detalle completo.

**Estado:** Abierto — el código queda listo para correr en un entorno donde `docker-java` sea compatible (ej. Docker Engine más antiguo, o una futura versión de Testcontainers que corrija esto).