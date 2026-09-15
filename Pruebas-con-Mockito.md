# Pruebas con Mockito

**Archivo:** `RegistryWithMockTest.java` — 11 pruebas.

Aíslan el caso de uso `Registry` simulando el puerto `RegistryRepositoryPort` con Mockito, sin base de datos real. Son pruebas **unitarias puras**.

## Casos cubiertos

| Test | Verifica |
|------|----------|
| `shouldReturnDuplicatedWhenRepoSaysExists` | Mock dice que el id existe → `DUPLICATED`, `save()` nunca se llama |
| `shouldSaveWhenPersonIsValid` | Mock dice que no existe → `VALID`, `save()` se invoca exactamente una vez |
| `shouldWrapPersistenceFailure` | Mock lanza `SQLException` → se traduce a `RegistryPersistenceException` |
| `shouldRejectUnderageWithoutTouchingRepository` | Reglas de negocio no tocan el repositorio (`verifyNoInteractions`) |
| `shouldReturnInvalidWhenPersonIsNull` | Persona nula → `INVALID` |
| `shouldReturnInvalidWhenIdIsNotPositive` | id ≤ 0 → `INVALID` |
| `shouldReturnDeadWhenPersonIsNotAlive` | No viva → `DEAD` |
| `shouldReturnInvalidAgeWhenAgeIsNegative` / `...ExceedsMaximum` | Edad imposible ≠ menor de edad |
| `shouldReturnUnderageWhenAgeIsZero` | **Valor límite**: edad=0 es `UNDERAGE`, no `INVALID_AGE` |
| `shouldAcceptTheMaximumAge` | **Valor límite**: edad=`MAX_AGE` exacta sigue siendo `VALID` |

## Ejemplo de uso de Mockito

```java
when(repo.existsById(7)).thenReturn(true);
...
verify(repo, never()).save(anyInt(), anyString(), anyInt(), anyBoolean());
```

`when(...)` configura el comportamiento simulado; `verify(...)` confirma qué interacciones ocurrieron (o no) con el mock.