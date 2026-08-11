# Guion — Explicación y demo del backend (con Postman)

Antes de empezar: ten `docker compose up` ya corriendo, y Postman abierto con la colección importada. No lo levantes en vivo frente al jurado — toma minutos y no aporta nada verlo cargar.

---

## 1. Arquitectura (apóyate en la diapositiva 4, o en el `docker compose ps`)

> "Este proyecto está armado como dos microservicios independientes: `users`, que maneja perfiles y roles, y `unifinanzas`, que maneja transacciones y metas de ahorro. Cada uno tiene su propia base de datos PostgreSQL — nunca se cruzan ni comparten tablas."

Corre en la terminal:
```bash
docker compose ps
```
> "Aquí ven los seis contenedores corriendo: las dos bases, pgAdmin, los dos microservicios, y nginx. Noten que solo nginx tiene un puerto publicado hacia mi máquina — el resto vive únicamente en la red interna de Docker."

## 2. Autenticación — sacar el token

En Postman, pestaña **Authorization** de la colección:
> "La autenticación corre por AWS Cognito, no por mi backend. Ningún microservicio tiene un endpoint de login."

Click en **Get New Access Token** → inicia sesión con un usuario de prueba → **Use Token**.

> "Con esto ya tengo un access_token real, válido, firmado por Cognito. A partir de aquí, Postman lo agrega automáticamente a cada petición."

## 3. Primer endpoint — perfil (JIT provisioning)

Ejecuta **Users Service → Get my profile**.

> "La primera vez que este usuario hace cualquier petición autenticada, no existe todavía un perfil local para él — se crea automáticamente en este momento. Esto se llama JIT provisioning. No hay un paso de registro separado."

Muestra el body de la respuesta: `cognitoSub`, `name`, `active`.

## 4. Caso de error — sin token (401)

Ejecuta **Error & Authorization Cases → 401 — no token at all**.

> "Aquí mando la misma petición pero sin ningún token. El backend la rechaza con 401 — y esto pasa antes de que la petición llegue a mi código de negocio, directo en la capa de seguridad de Spring."

## 5. Caso de error — rol insuficiente (403)

Ejecuta **Error & Authorization Cases → 403 — authenticated but wrong role**.

> "Este usuario está autenticado, pero no pertenece al grupo ADMIN en Cognito — así que aunque el token es válido, no tiene permiso para esta ruta específica. 403, no 401: la diferencia es 'quién eres' contra 'qué puedes hacer'."

## 6. Crear una transacción

Ejecuta **Finance Service — Transactions → Create a transaction** (edita el body si quieres mostrar un ingreso real, ej. `"type": "INCOME", "amount": 200`).

> "Cada transacción es un ingreso o un gasto. El borrado es lógico — nunca se elimina físicamente una fila."

## 7. La parte más interesante: un aporte

> "Ahora la parte de la que quiero hablar con más detalle. En este proyecto, un aporte a una meta NO crea dinero — toma parte de una transacción de ingreso que ya existe."

Ejecuta **Finance Service — Contributions → Contribute to a goal** (con el `transactionId` de la transacción que acabas de crear).

> "Miren el body: mando el id de la transacción de origen, y el monto. El backend valida en cadena: que la transacción sea mía, que sea de tipo INCOME, que no haya excedido ya su monto total entre todos sus aportes, y que este aporte no supere lo que le falta a la meta."

Ejecuta ahora **Error & Authorization Cases → 400 — contribution amount exceeds what's left on the transaction** para mostrar el rechazo.

> "Si intento aportar más de lo que esa transacción tiene disponible, me lo rechaza con 400 — nunca deja que una transacción de $200 termine financiando $500 entre varias metas."

## 8. Logs en vivo (el diferenciador de calidad)

Antes de correr el siguiente request, abre otra terminal:
```bash
docker compose logs -f unifinanzas
```

Ejecuta cualquier request de nuevo y señala la salida:
> "Cada línea sigue el mismo formato: timestamp, nivel, el usuario que hizo la petición, el evento, y el mensaje. Este `sub` no lo escribo yo a mano en cada log — viaja automáticamente desde el token durante toda la petición. Y esto no es solo para lo que sale bien: las peticiones rechazadas con 401 también quedan registradas, para que quede rastro completo de todo lo que pasa."

## 9. Base de datos — pgAdmin

Abre `http://localhost:5050`.
> "Las dos conexiones a las bases ya vienen pre-registradas — no tuve que agregarlas a mano. Aquí pueden ver el modelo: `transactions`, `goals`, y `contributions` conectadas entre sí, todo dentro de la misma base de `unifinanzas`, sin ninguna relación hacia la base de `users`."

## 10. Cierre del backend

> "Eso es el backend: dos microservicios, autenticación delegada completamente a Cognito, un estándar de logging consistente, y reglas de negocio que protegen la integridad del dinero incluso a nivel de validación, no solo de datos."
