# Conclusiones y Reflexión Final

## ¿Qué capas fueron más difíciles de probar y por qué?

La capa de `infrastructure.persistence` fue la más difícil, no por el código en sí, sino por el entorno: Testcontainers, que depende de que Docker esté correctamente accesible desde Java, chocó con una incompatibilidad entre la librería `docker-java` y una versión reciente de Docker Engine (ver Defecto 02). El código de las pruebas quedó correcto y bien diseñado, pero no pudo ejecutarse en esta máquina.

## ¿Qué beneficios observas en usar mocks frente a H2 o base real?

Los mocks son órdenes de magnitud más rápidos y permiten simular escenarios casi imposibles de provocar con una base real (por ejemplo, una `SQLException` a mitad de una consulta). Pero solo verifican que el caso de uso *colaboró* correctamente con su puerto — nunca prueban que el SQL esté bien escrito o que los datos realmente queden guardados. H2 sí lo prueba, a cambio de ser más lento y, como se vio con Testcontainers, no ser 100% fiel a producción.

## ¿Cómo mejorarías el diseño de `RegistryController` o `RegistryRepository`?

`RegistryController` podría beneficiarse de un mapeo explícito entre `RegisterResult` y el código HTTP correspondiente (por ejemplo, `409 Conflict` para `DUPLICATED` en vez de `200 OK` con texto plano), lo cual haría el contrato HTTP más semánticamente correcto y más fácil de consumir para terceros. `RegistryRepository` podría extraerse a una interfaz por motor (H2/Postgres) más explícita en vez de aceptar la URL JDBC directamente, para hacer más visible en el tipo qué motor se está usando.

## ¿Qué aprendiste sobre integración continua al ejecutar tus pruebas con Maven y JaCoCo?

Que `mvn test` y `mvn verify` cubren conjuntos de pruebas completamente distintos (Surefire vs. Failsafe), y que sin las cuatro ejecuciones de JaCoCo (unitarias + integración, cada una con su `prepare-agent` y su `report`) es imposible calcular una cobertura real combinada — cada suite genera su propio archivo `.exec` por separado, y hace falta un paso explícito de `merge` para fusionarlos en un solo número. También aprendí que un pipeline de CI real necesitaría manejar con cuidado el caso de Testcontainers cuando Docker no está disponible o es incompatible, para no bloquear todo el build por eso.