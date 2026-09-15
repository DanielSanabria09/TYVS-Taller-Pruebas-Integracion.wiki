# Pruebas de Sistema (HTTP)

**Archivo:** `RegistryControllerIT.java` — 6 pruebas.

Levantan la aplicación completa en un puerto aleatorio (`RANDOM_PORT`) y la ejercitan por HTTP con `TestRestTemplate`, como lo haría un cliente real — caja negra total, sin conocer clases internas.

## Casos cubiertos

| Test | Entrada | Resultado |
|------|---------|-----------|
| `shouldRegisterValidPerson` | Datos válidos | `200 OK`, body `"VALID"` |
| `shouldReturnDuplicatedWhenIdAlreadyRegistered` | Mismo id dos veces | `200 OK`, `"DUPLICATED"` |
| `shouldReturnUnderageWhenPersonIsMinor` | edad=17 | `200 OK`, `"UNDERAGE"` |
| `shouldReturnDeadWhenPersonIsNotAlive` | alive=false | `200 OK`, `"DEAD"` |
| `shouldReturnInvalidAgeWhenAgeIsImpossible` | edad=-1 | `200 OK`, `"INVALID_AGE"` |
| `shouldReturnBadRequestWhenGenderIsNotValid` | gender="X" (no es un valor del enum) | `400 Bad Request` |

## Detalle de diseño importante

`edad=-1` **no** produce un error HTTP: el JSON es válido, así que el controller responde `200 OK` con `INVALID_AGE` como texto — es una decisión de negocio, no un error de formato. En cambio, `gender="X"` sí rompe la deserialización JSON (no es un valor del enum `Gender`), y el `@RestControllerAdvice` (`RegistryExceptionHandler`) lo convierte en `400 Bad Request` en vez de un `500` interno.