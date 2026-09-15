# Contract Testing con Pact

**Archivos:** `CertificadoServicePactTest.java` (consumidor, 3 pruebas) + `RegistraduriaProviderPactIT.java` (proveedor, 3 interacciones verificadas).

## El problema que resuelve

Ni el mock, ni H2, ni la prueba de sistema del proveedor contra sí mismo detectan que el **contrato HTTP** entre dos servicios se rompió. Pact sí.

## Cómo funciona

1. El **consumidor** (`certificados`) declara qué espera del proveedor y corre contra un servidor simulado — genera un archivo de pacto en `target/pacts/`.
2. El **proveedor** (`registraduria`) lee ese pacto y verifica, en su propio pipeline, que sigue cumpliéndolo. Los dos servicios nunca se levantan juntos.

## Interacciones del pacto

| Interacción | `@State` | Resultado esperado |
|---|---|---|
| Votante válido | "no hay ningún votante registrado con id 900" | `VALID` → certificado `CERT-900` |
| Votante duplicado | "ya existe un votante registrado con id 901" | `DUPLICATED` → sin certificado |
| Votante menor de edad | "no hay ninguna restricción de estado..." (vacío intencionalmente) | `UNDERAGE` → sin certificado |

## Experimento: ruptura de contrato (reto del taller)

Se renombró el campo `id` → `documento` **solo en el consumidor** (`RegistraduriaClient` y su pacto), sin tocar el proveedor real.

- **Resultado en el consumidor:** `mvn test` pasó en verde — el mock solo valida contra lo que el propio consumidor declaró.
- **Resultado en el proveedor:** `mvn verify -Dit.test=RegistraduriaProviderPactIT` **falló** en las 3 interacciones — el `PersonDTO` real seguía esperando `id`.

**Conclusión:** solo la verificación del proveedor contra el pacto real detecta esta clase de ruptura. Ninguna prueba unitaria, de integración con H2, o de sistema aislada la habría detectado antes de llegar a producción.