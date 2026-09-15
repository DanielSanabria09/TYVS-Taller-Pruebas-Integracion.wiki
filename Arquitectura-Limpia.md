# Arquitectura Limpia
src/
└── main/
    └── java/
        └── edu/
            └── unisabana/
                └── tyvs/
                    ├── registry/
                    │   ├── domain/
                    │   │   └── model/
                    │   │       ├── Person
                    │   │       ├── Gender
                    │   │       ├── RegisterResult
                    │   │       └── PersonDTO
                    │   │
                    │   ├── application/
                    │   │   ├── usecase/
                    │   │   │   ├── Registry (caso de uso)
                    │   │   │   └── RegistryPersistenceException
                    │   │   │
                    │   │   └── port/
                    │   │       └── out/
                    │   │           └── RegistryRepositoryPort (interfaz, sin JDBC)
                    │   │
                    │   ├── infrastructure/
                    │   │   └── persistence/
                    │   │       ├── RegistryRepository (implementación JDBC)
                    │   │       └── RegistryRecord
                    │   │
                    │   ├── config/
                    │   │   └── RegistryConfig (cableado de dependencias)
                    │   │
                    │   └── delivery/
                    │       └── rest/
                    │           ├── RegistryController
                    │           └── RegistryExceptionHandler
                    │
                    └── certificados/
                        ├── CertificadoService
                        └── RegistraduriaClient (consumidor Pact)