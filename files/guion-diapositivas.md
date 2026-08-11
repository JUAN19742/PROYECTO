# Guion corto — Presentación de diapositivas

Pensado para ~5-6 minutos, 30-40 segundos por diapositiva. Habla con naturalidad, esto es una guía, no algo para leer palabra por palabra.

---

**Diapositiva 1 — Portada**
"Buenos días/tardes. Mi proyecto se llama UniFinanzas: una aplicación de finanzas personales pensada específicamente para estudiantes universitarios."

**Diapositiva 2 — ¿Por qué UniFinanzas?**
"Partí de tres problemas reales: los estudiantes no llevamos un registro claro de nuestros gastos, las metas de ahorro se abandonan porque no hay forma de ver el progreso, y las apps de finanzas que ya existen no están pensadas para ingresos irregulares como una mesada o una beca."

**Diapositiva 3 — ¿Qué hace la app?**
"La app tiene cuatro funciones centrales: registrar transacciones, crear metas de ahorro, un sistema de aportes que conecta ambas cosas de forma real —ya les explico eso—, y todo disponible tanto por API como en una app nativa de Android."

**Diapositiva 4 — Arquitectura**
"Por dentro son dos microservicios independientes, cada uno con su propia base de datos: users, que maneja perfiles y roles, y unifinanzas, que maneja transacciones y metas. nginx es el único punto de entrada — nadie puede saltarse la autenticación yendo directo a un microservicio. Y ninguno de los dos emite tokens: eso lo hace exclusivamente AWS Cognito."

**Diapositiva 5 — El diseño de un aporte**
"Esta es la parte de la que estoy más orgulloso. Un aporte a una meta no crea dinero de la nada: toma parte de una transacción de ingreso que ya registraste. Si tienes un ingreso de $200, puedes repartirlo entre varias metas, pero nunca financiar más de $200 en total. Y una meta nunca se puede sobre-financiar más allá de su objetivo."

**Diapositiva 6 — Seguridad**
"La seguridad corre completamente sobre AWS Cognito: valido la firma, el emisor y la expiración de cada token, el rol de cada usuario viene directo de los grupos de Cognito, y en la app móvil el login usa PKCE, el estándar de seguridad para apps sin secretos embebidos."

**Diapositiva 7 — App móvil**
"La app móvil es nativa, en Kotlin con Jetpack Compose. El login abre la pantalla oficial de Cognito — la app nunca ve tu contraseña. Desde ahí puedes ver tu dashboard, gestionar transacciones y metas, todo con la misma lógica de negocio del backend."

**Diapositiva 8 — Stack tecnológico**
"En resumen: Kotlin y Spring Boot en el backend, PostgreSQL, Docker y nginx en infraestructura, y Kotlin con Jetpack Compose del lado móvil."

**Diapositiva 9 — Calidad**
"Cuidé también las prácticas de calidad: un formato de logging estándar en toda la plataforma, pruebas automatizadas, una colección de Postman con aserciones, y todo el sistema se levanta con un solo comando."

**Diapositiva 10 — Cierre**
"Eso es UniFinanzas. Con gusto paso a la demo en vivo, o resuelvo cualquier pregunta."
