# Taller de Pruebas de Integración y Sistema — Registraduría

**Autor:** Daniel Sanabria — danielsansol@unisabana.edu.co
**Curso:** Testing y Validación de Software — Universidad de La Sabana

## Descripción del dominio

Este proyecto simula el sistema de registro de votantes de una Registraduría. El caso de uso central, `Registry`, valida a una persona (edad, estado vital, id) y decide si puede registrarse como votante, devolviendo uno de seis resultados: `VALID`, `DUPLICATED`, `UNDERAGE`, `DEAD`, `INVALID_AGE`, `INVALID`.

A partir de este taller se agregó `certificados`, un segundo servicio que consume el endpoint `/register` de la Registraduría y emite un certificado electoral solo si el voto es válido — este es el **consumidor** en la parte de contract testing con Pact.

## Propósito del taller

Diseñar e implementar pruebas de **integración** y de **sistema** (más allá de las unitarias) usando H2, Mockito, Testcontainers, Pact y Spring Boot Test, sobre una arquitectura limpia (`domain`, `application`, `infrastructure`, `delivery`).

## Índice de páginas

- [Tipos de Pruebas](Tipos-de-Pruebas)
- [Arquitectura Limpia](Arquitectura-Limpia)
- [Pruebas de Integración (H2)](Pruebas-de-Integracion-H2)
- [Pruebas con Mockito](Pruebas-con-Mockito)
- [Pruebas con Testcontainers](Pruebas-con-Testcontainers)
- [Contract Testing con Pact](Contract-Testing-Pact)
- [Pruebas de Sistema (HTTP)](Pruebas-de-Sistema-HTTP)
- [Resultados y Cobertura (JaCoCo)](Resultados-Cobertura)
- [Matriz de Pruebas](Matriz-de-Pruebas)
- [Conclusiones y Reflexión Final](Conclusiones-Reflexion)