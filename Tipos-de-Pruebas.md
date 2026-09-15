# Tipos de Pruebas

| Tipo | Qué valida | Ejemplo en este proyecto | Velocidad |
|------|-----------|---------------------------|-----------|
| **Unitaria** | Una clase aislada, con dobles de prueba para todo colaborador | `RegistryWithMockTest` | Milisegundos |
| **Integración** | Que dos o más módulos reales trabajen bien juntos | `RegistryIT` (Registry + H2 real), `RegistryRepositoryPostgresIT` (+ PostgreSQL real) | Décimas de segundo a segundos |
| **Contrato (contract testing)** | Que el acuerdo HTTP entre dos servicios se mantenga, sin levantarlos juntos | `CertificadoServicePactTest` (consumidor) + `RegistraduriaProviderPactIT` (proveedor) | Segundos |
| **Sistema (caja negra)** | El comportamiento completo, a través de la interfaz pública (HTTP) | `RegistryControllerIT` | Segundos |

## Por qué no basta con una sola técnica

Cada técnica tiene un punto ciego que las demás cubren:

- Un **mock** siempre responde lo que se le dijo que respondiera — no detecta que el proveedor real cambió su contrato.
- **H2** no es PostgreSQL: difiere en dialecto SQL y en el plegado de mayúsculas/minúsculas de los identificadores.
- Una prueba de **sistema** contra el propio proveedor no sabe qué espera el consumidor del otro lado.
- **Pact** cierra ese último hueco, verificando el contrato sin levantar los dos servicios a la vez.