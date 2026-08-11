# UniFinanzas — Backlog actualizado (para copiar a Jira)

Última actualización: reconstruido a partir de todo lo que ya está hecho y subido a GitHub, tanto en `ae_2026_01_rueda_1462_unifinanzas` (backend) como en `unifinanzas-movil` (app móvil).

---

## Épicas

| # | Épica | Estado |
|---|---|---|
| EP1 | Arquitectura e Infraestructura | ✅ Completa |
| EP2 | Autenticación y Autorización | ✅ Completa |
| EP3 | Gestión de Usuarios | ✅ Completa |
| EP4 | Gestión de Transacciones | ✅ Completa |
| EP5 | Gestión de Metas de Ahorro y Aportes | ✅ Completa |
| EP6 | Calidad y Pruebas | ⚠️ En verificación (ver HU-17) |
| EP7 | Aplicación Móvil | ✅ Completa |
| EP8 | Cumplimiento de Rúbrica (Arquitectura Empresarial) | ✅ Completa |

---

## Sprint 0 — 15 al 21 de julio de 2026

| HU | Título | Épica | Estado |
|---|---|---|---|
| HU-01 | Estructura base del repo multi-módulo | EP1 | ✅ |
| HU-02 | Autenticación con AWS Cognito | EP2 | ✅ |
| HU-03 | Validación de tokens JWT sin manejar contraseñas | EP2 | ✅ |
| HU-08 | Registrar transacciones de ingresos y gastos | EP4 | ✅ |
| HU-09 | Editar y eliminar transacciones sin perder el historial | EP4 | ✅ |

## Sprint 1 — 22 al 28 de julio de 2026

| HU | Título | Épica | Estado |
|---|---|---|---|
| HU-05 | Creación automática de perfil (JIT provisioning) | EP3 | ✅ |
| HU-10 | Crear metas de ahorro categorizadas | EP5 | ✅ |
| HU-11 | Editar y eliminar metas sin perder el historial | EP5 | ✅ |
| HU-12 | Aportar a metas y marcado automático como cumplida | EP5 | ✅ |
| HU-13 | Historial completo de aportes por meta | EP5 | ✅ |

## Sprint 2 — 29 de julio al 4 de agosto de 2026

| HU | Título | Épica | Estado |
|---|---|---|---|
| HU-04 | Rol de usuario desde grupos de Cognito | EP2 | ✅ |
| HU-06 | Admin: ver lista de usuarios | EP3 | ✅ |
| HU-07 | Admin: activar/desactivar cuentas | EP3 | ✅ |
| HU-14 | Punto único de entrada con nginx | EP1 | ✅ |
| HU-15 | Contenerización con Docker y bases de datos persistentes | EP1 | ✅ |
| HU-16 | Manejo de errores consistente | EP1 | ✅ |
| HU-17 | Pruebas unitarias y de integración | EP6 | ⚠️ **Escritas, pendiente confirmar que compilan y pasan** (ver nota abajo) |

### Sub-tareas de HU-18 (Aplicación móvil) — 27 de julio al 4 de agosto de 2026, en paralelo

| Tarea | Título | Rama |
|---|---|---|
| HU-18.1 | Estructura base del proyecto Android y tema visual | `feature/SCRUM-31` |
| HU-18.2 | Capa de datos, red y autenticación | `feature/SCRUM-32` |
| HU-18.3 | Login con Cognito Hosted UI y navegación | `feature/SCRUM-33` |
| HU-18.4 | Dashboard | `feature/SCRUM-34` |
| HU-18.5 | Gestión de transacciones | `feature/SCRUM-35` |
| HU-18.6 | Gestión de metas y aportes | `feature/SCRUM-36` |
| HU-18.7 | Onboarding de nombre de usuario | `feature/SCRUM-37` |
| HU-18.8 | Fix: plugin del compilador de Compose (Kotlin 2.0) | `bugfix/SCRUM-38` |
| HU-18.9 | Documentación del README móvil | `docs/SCRUM-39` |

## Sprint 3 — 5 de agosto de 2026 — Cumplimiento de rúbrica + rediseño de aportes

| Tarea | Título | Épica | Estado |
|---|---|---|---|
| HU-20 | Monorepo único, nginx como puerto único, healthcheck por servicio, Cognito por variables de entorno | EP8 | ✅ |
| HU-21 | Estándar de logging (formato fijo, sub en MDC, entrada/salida de cada petición) | EP8 | ✅ |
| HU-22 | pgAdmin con conexiones pre-registradas | EP8 | ✅ |
| HU-23 | Colección de Postman con environment separado y aserciones | EP8 | ✅ |
| HU-19 | Los aportes se financian desde una transacción de ingreso real (no se crea dinero) | EP5 | ✅ |
| HU-19.1 | Un aporte nunca puede superar el monto restante de la meta (`remainingAmount`) | EP5 | ✅ |

---

## Nota sobre HU-17 (pendiente de cerrar)

Los tests existen (unitarios de `services`/`mappers`, y de integración de seguridad con 401/403 reales) en ambos microservicios, pero la última vez que se intentó correrlos apareció:
1. Un error de Gradle ("Failed to load JUnit Platform") — **ya resuelto**, agregando `testRuntimeOnly("org.junit.platform:junit-platform-launcher")`.
2. Errores de importación en varios archivos de test (`Unresolved reference 'mock'`, `'whenever'`, etc.) — **sin resolver todavía**, falta ver el `build.gradle.kts` completo para diagnosticar.

Hasta que esto se confirme corriendo en verde, HU-17 se mantiene en ⚠️, no en ✅.

---

## Cómo pegar esto en Jira

Jira no importa tablas Markdown directo — la forma más rápida:
1. Abre el proyecto → Backlog
2. Por cada fila de las tablas de arriba, crea una historia con ese título, asígnala al Sprint correspondiente, y márcala como "Done" si dice ✅ o "In Progress" si dice ⚠️
3. Las sub-tareas de HU-18 pueden ir como sub-tasks colgando de la historia HU-18 "Aplicación móvil completa"
