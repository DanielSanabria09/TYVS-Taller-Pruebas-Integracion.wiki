# Resultados de Cobertura (JaCoCo)

## Cobertura combinada (unitarias + integración fusionadas)

**Total: 79% de instrucciones, 66% de ramas** (457 de 578 instrucciones cubiertas).

| Paquete | Cobertura |
|---------|-----------|
| `application.usecase` | 100% |
| `certificados` | 100% |
| `config` | 100% |
| `domain.model` | 96% |
| `delivery.rest` | 80% |
| `domain.model.rq` | 67% |
| `registry` (raíz) | 37% |
| `infrastructure.persistence` | 56% |

## Por qué no se llegó al 80% exacto

El paquete más bajo, `infrastructure.persistence` (56%), es justo el código que iban a ejercitar las pruebas de `RegistryRepositoryPostgresIT` — bloqueadas por el [Defecto 02](Pruebas-con-Testcontainers) (incompatibilidad de Docker/Testcontainers en este entorno). Con esas 5 pruebas corriendo, la cobertura de ese paquete y el global subirían notablemente.

Los paquetes que exige la rúbrica explícitamente (`application` y `delivery`) **sí superan el 70%** exigido: 100% y 80% respectivamente.

## Cómo se generó

El `pom.xml` incluye ejecuciones separadas de JaCoCo para Surefire (`report`) y Failsafe (`report-integration`), más un paso adicional de **merge** (`merge-results` + `merged-report`) que fusiona ambos archivos `.exec` en un solo reporte combinado real, en `target/site/jacoco-merged/index.html`.