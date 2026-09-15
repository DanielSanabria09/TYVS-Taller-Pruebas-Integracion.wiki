# Arquitectura Limpia
- `src/main/java/edu/unisabana/tyvs/`
  - `registry/`
    - `domain/model/`
      - `Person`
      - `Gender`
      - `RegisterResult`
      - `PersonDTO`
    - `application/`
      - `usecase/`
        - `Registry` — caso de uso
        - `RegistryPersistenceException`
      - `port/out/`
        - `RegistryRepositoryPort` — interfaz, sin JDBC
    - `infrastructure/`
      - `persistence/`
        - `RegistryRepository` — implementación JDBC
        - `RegistryRecord`
    - `config/`
      - `RegistryConfig` — cableado de dependencias
    - `delivery/rest/`
      - `RegistryController`
      - `RegistryExceptionHandler`
  - `certificados/`
    - `CertificadoService`
    - `RegistraduriaClient` — consumidor Pact


## Por capa

- **`domain`**: reglas y datos puros, sin dependencias externas.
- **`application`**: coordina el caso de uso (`Registry`) dependiendo solo del *puerto* `RegistryRepositoryPort`, nunca de JDBC directamente.
- **`infrastructure`**: implementa ese puerto contra una base de datos real (H2 o PostgreSQL) — es la única capa que sabe de SQL.
- **`delivery`**: expone el caso de uso vía REST (`RegistryController`) y traduce excepciones a códigos HTTP (`RegistryExceptionHandler`).

## Por qué facilita las pruebas

Como `Registry` depende de una interfaz (`RegistryRepositoryPort`) y no de una clase concreta, se puede probar de dos formas sin tocar su código:

1. Inyectando un **mock** del puerto → prueba unitaria rápida.
2. Inyectando la implementación **real** sobre H2 o Postgres → prueba de integración.