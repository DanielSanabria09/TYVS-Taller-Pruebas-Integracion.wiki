# Matriz de Pruebas de Integración

| Caso | Entrada | Resultado esperado | Tipo | Test que lo valida |
|------|---------|---------------------|------|---------------------|
| Persona válida | id=100, edad=30, viva | `VALID` | H2 | `RegistryIT.shouldRegisterValidPerson()` |
| Persona duplicada | id=100 registrado dos veces | `DUPLICATED` | H2 | `RegistryIT.shouldPersistValidVoterAndRejectDuplicates()` |
| Persona menor de edad | edad=17 | `UNDERAGE` | H2 | `RegistryIT.shouldReturnUnderageWhenPersonIsMinor()` |
| Edad negativa | edad=-1 | `INVALID_AGE` | H2 | `RegistryIT.shouldReturnInvalidAgeWhenAgeIsNegative()` |
| Edad excede el máximo | edad=121 | `INVALID_AGE` | H2 | `RegistryIT.shouldReturnInvalidAgeWhenAgeExceedsBiologicalLimit()` |
| Persona fallecida | alive=false | `DEAD` | H2 | `RegistryIT.shouldReturnDeadWhenPersonIsNotAlive()` |
| Id inválido | id=0 | `INVALID` | H2 | `RegistryIT.shouldReturnInvalidWhenIdIsNotPositive()` |
| Duplicado sin base de datos | mock dice que el id existe | `DUPLICATED` | Mock | `RegistryWithMockTest.shouldReturnDuplicatedWhenRepoSaysExists()` |
| Persona válida (mock) | mock dice que el id no existe | `VALID` + `save()` invocado | Mock | `RegistryWithMockTest.shouldSaveWhenPersonIsValid()` |
| Fallo de persistencia | el puerto lanza `SQLException` | `RegistryPersistenceException` | Mock | `RegistryWithMockTest.shouldWrapPersistenceFailure()` |
| Menor sin tocar el repo | edad=17 | `UNDERAGE`, sin interacciones con repo | Mock | `RegistryWithMockTest.shouldRejectUnderageWithoutTouchingRepository()` |
| Persona nula | person=null | `INVALID` | Mock | `RegistryWithMockTest.shouldReturnInvalidWhenPersonIsNull()` |
| Valor límite: edad=0 | edad=0 | `UNDERAGE` | Mock | `RegistryWithMockTest.shouldReturnUnderageWhenAgeIsZero()` |
| Valor límite: edad máxima | edad=MAX_AGE | `VALID` | Mock | `RegistryWithMockTest.shouldAcceptTheMaximumAge()` |
| Registro exitoso vía HTTP | POST /register, datos válidos | 200, "VALID" | HTTP | `RegistryControllerIT.shouldRegisterValidPerson()` |
| Duplicado vía HTTP | POST /register, id repetido | 200, "DUPLICATED" | HTTP | `RegistryControllerIT.shouldReturnDuplicatedWhenIdAlreadyRegistered()` |
| Menor de edad vía HTTP | POST /register, edad=17 | 200, "UNDERAGE" | HTTP | `RegistryControllerIT.shouldReturnUnderageWhenPersonIsMinor()` |
| Fallecido vía HTTP | POST /register, alive=false | 200, "DEAD" | HTTP | `RegistryControllerIT.shouldReturnDeadWhenPersonIsNotAlive()` |
| Edad imposible vía HTTP | POST /register, edad=-1 | 200, "INVALID_AGE" | HTTP | `RegistryControllerIT.shouldReturnInvalidAgeWhenAgeIsImpossible()` |
| Género inválido (negativo) | gender="X" | 400 Bad Request | HTTP | `RegistryControllerIT.shouldReturnBadRequestWhenGenderIsNotValid()` |
| Persistencia y duplicado real | Postgres real vía Testcontainers | `VALID` luego `DUPLICATED` | Testcontainers | `RegistryRepositoryPostgresIT.shouldPersistAndRejectDuplicate()` *(bloqueado, Defecto 02)* |
| Lectura fiel de datos | insertar y releer | mismos valores | Testcontainers | `RegistryRepositoryPostgresIT.shouldRoundTripRecord()` *(bloqueado)* |
| Divergencia H2 vs PostgreSQL | `SELECT "name"` con comillas | resuelve en PostgreSQL | Testcontainers | `RegistryRepositoryPostgresIT.shouldResolveQuotedLowercaseIdentifier()` *(bloqueado)* |
| Contrato válido | pacto `votanteValido` | interacción verificada | Pact | `RegistraduriaProviderPactIT.verificarPacto()` |
| Contrato duplicado | pacto `votanteDuplicado` | interacción verificada | Pact | `RegistraduriaProviderPactIT.verificarPacto()` |
| Contrato menor de edad | pacto `votanteMenorDeEdad` | interacción verificada | Pact | `RegistraduriaProviderPactIT.verificarPacto()` |