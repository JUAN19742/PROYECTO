# UniFinanzas — Cómo funciona el código, explicado

Esto es para que entiendas (y puedas explicar tú mismo) qué hace cada parte, no solo que la tengas. Está organizado de "afuera hacia adentro": primero cómo entra una petición, después qué hace con ella.

---

# PARTE 1 — BACKEND

## 1.1 — El punto de entrada: nginx

Todo lo que llega de fuera pasa primero por **nginx** (`nginx/nginx.conf`). Su único trabajo es mirar la ruta de la URL y reenviar la petición al microservicio correcto, sin tocar el contenido:
- `/users/*` y `/admin/*` → al microservicio `users` (puerto 8081)
- `/finance/*` → al microservicio `unifinanzas` (puerto 8082)

Es el **único** contenedor con un puerto publicado hacia tu máquina (`8080`). Los microservicios y las bases de datos usan `expose:` en vez de `ports:` — existen dentro de la red interna de Docker, pero nadie de afuera puede pegarles directo. Esto es a propósito: si alguien quisiera saltarse la autenticación yendo directo al microservicio, no puede — ni siquiera sabe que existe ese puerto.

## 1.2 — Cómo se valida quién eres: Cognito + Spring Security

Ninguno de los dos microservicios tiene un endpoint de login. Eso es trabajo exclusivo de AWS Cognito. Lo que cada microservicio SÍ hace es **validar** el token que ya trae la petición:

- **`SecurityConfig.kt`** — define qué rutas necesitan autenticación (`/admin/**` necesita rol ADMIN, todo lo demás solo necesita estar logueado) y activa la validación automática del JWT contra las llaves públicas de Cognito.
- **`CognitoJwtAuthenticationConverter.kt`** — Spring valida que el token sea auténtico y no haya expirado, pero no sabe qué "rol" tiene esa persona dentro de tu app. Esta clase lee el claim `cognito:groups` del token (los grupos a los que perteneces en Cognito) y los convierte en roles de Spring Security (`ROLE_ADMIN`, `ROLE_STUDENT`).
- **`SubMdcFilter.kt`** — corre justo después de que el token se valida. Guarda el `sub` (el identificador único de tu usuario en Cognito) en un lugar especial (MDC) para que **todos** los logs que se generen durante esa petición sepan de quién es, sin que tengas que pasarlo a mano por cada función.
- **`RequestLoggingFilter.kt`** — corre **antes** que la seguridad. Por eso, hasta una petición sin token (que Spring rechaza con 401 antes de llegar a ningún controller) queda registrada en los logs — este filtro ya escribió la línea de "llegó una petición" antes de que la rechacen.

**Por qué importa esto:** ni `users` ni `unifinanzas` necesitan hablarse entre sí para saber si eres admin. El rol viaja completo dentro del token. Eso es lo que se llama un "Resource Server puro".

## 1.3 — El microservicio `users`

**Qué guarda:** un perfil local por cada persona (`User`: id, `cognitoSub`, email, nombre, activo).

**`UserService.kt`** tiene dos responsabilidades:
- `getOrCreateProfile()` — la primera vez que alguien llega con un token válido, no existe todavía su perfil local. Se crea automáticamente ahí mismo (esto se llama **JIT provisioning** — Just-In-Time). No hay un paso de "registro" separado.
- `updateStatus()` — solo para admins: activa o desactiva una cuenta. Esto actualiza tu base de datos local Y, si hay credenciales de AWS configuradas, también llama a Cognito para deshabilitar la cuenta de verdad ahí. Si esas credenciales no están (como en el entorno de desarrollo), el intento a Cognito falla en silencio — **nunca rompe el resto de la operación** (`CognitoAdminService.kt` atrapa ese error y solo deja un warning en el log).

## 1.4 — El microservicio `unifinanzas` (finanzas)

Tres entidades, y la relación entre ellas es lo más importante para entender de este proyecto:

### Transaction
Un ingreso o un gasto. Campos: categoría (texto libre pero controlado desde la app), tipo (`INCOME`/`EXPENSE`), monto, fecha, descripción opcional. Se puede editar y "eliminar" — pero el borrado es **lógico** (`deleted = true`), la fila nunca se borra físicamente de la base.

### Goal
Una meta de ahorro: nombre, categoría, monto objetivo, monto actual, fecha límite, estado (`ACTIVE`/`COMPLETED`). `GoalMapper.kt` calcula un campo extra al vuelo, `remainingAmount` (`targetAmount - currentAmount`), para que el cliente no tenga que restar.

### Contribution — la pieza más interesante
Un aporte a una meta. **No crea dinero.** Un aporte es tomar parte de una transacción de ingreso que **ya existe** y decir "esto lo destino a esta meta". Por eso `Contribution` es lo que se llama una **entidad débil**: una fila solo tiene sentido si existe, al mismo tiempo, la `Goal` a la que aporta Y la `Transaction` de la que sale el dinero.

`GoalService.contribute()` valida, en este orden:
1. La meta es tuya y no está borrada
2. La meta no está ya `COMPLETED`
3. El monto no supera lo que falta para llegar a la meta (nunca te dejaría "sobre-financiar")
4. La transacción existe, es tuya, y es de tipo `INCOME` (una `EXPENSE` no puede financiar nada)
5. El monto, sumado a lo que ya se aportó antes usando esa misma transacción, no supera el total de esa transacción — así una transacción de $200 nunca "se gasta" dos veces

## 1.5 — Manejo de errores: `GlobalExceptionHandler`

En vez de que cada controller tenga su propio `try/catch`, existe una sola clase que atrapa cada tipo de excepción de negocio (`TransactionNotFoundException`, `GoalNotOwnedException`, etc.) y la traduce a un código HTTP y un cuerpo JSON consistente (`{"status": 404, "error": "...", "message": "..."}`). Así todos los errores del API se ven igual, sin importar en qué parte del código ocurrieron.

## 1.6 — El estándar de logging

Cada línea de log sigue el mismo formato:
```
timestamp | LEVEL | servicio | sub=<usuario> | logger | event=<evento> | msg=<mensaje>
```
Esto no lo escribe cada desarrollador a mano cada vez — el timestamp/nivel/servicio los pone Logback automáticamente, y el `sub` lo pone `SubMdcFilter` (ver 1.2). Lo único que cada `Service` escribe explícitamente es el `event=` y el `msg=` cuando pasa algo importante (`event=transaction.created`, `event=goal.completed`, etc.). Además, cada actualización dice explícitamente el valor anterior y el nuevo (`previousAmount=... newAmount=...`) — eso es la auditoría.

## 1.7 — Docker Compose: cómo se arma todo

Un solo `docker-compose.yml` levanta 6 contenedores: dos bases Postgres (una por microservicio), pgAdmin, los dos microservicios, y nginx. Cada Postgres tiene un `healthcheck` (`pg_isready`), y cada microservicio espera a que SU base esté saludable antes de arrancar (`depends_on: condition: service_healthy`) — nunca intenta conectarse a una base que todavía no está lista.

---

# PARTE 2 — APLICACIÓN MÓVIL

## 2.1 — Arquitectura general: MVVM sin framework de DI

Cada pantalla tiene un `Screen` (la interfaz, en Compose) y un `ViewModel` (el estado y la lógica). El `ViewModel` nunca habla directo con la red — siempre a través de un `Repository`.

`AppContainer.kt` es el único lugar donde se "arma" todo a mano: crea los `Retrofit`, los `Repository`, y se los pasa a cada `ViewModel` cuando una pantalla lo necesita (vía `GenericViewModelFactory`). No se usa Hilt/Dagger a propósito — así el flujo de dependencias se puede seguir leyendo un solo archivo.

## 2.2 — Cómo la app le habla al backend

- **`ApiConfig.kt`** — define las URLs base: `10.0.2.2:8080` para llegar a tu nginx local desde el emulador, y el dominio de Cognito.
- **`FinanceApi.kt` / `UsersApi.kt`** — interfaces de Retrofit, un método por endpoint del backend (calcan exactamente los endpoints reales).
- **`AuthInterceptor.kt`** — antes de que CUALQUIER petición salga hacia el backend, este interceptor le agrega el header `Authorization: Bearer <token>` automáticamente. Ninguna pantalla tiene que acordarse de hacerlo.
- **`safeCall()`** (`util/SafeCall.kt`) — envuelve cada llamada Retrofit y la convierte en un `ApiResult.Success` o `ApiResult.Error`, ya con el mensaje de error extraído del JSON que manda el backend. Cada `Repository` es una capa fina sobre esto.

## 2.3 — Cómo funciona el login (esto es lo más particular del proyecto)

La app **nunca muestra un formulario de usuario/contraseña propio**. En vez de eso:
1. El botón "Continuar con Cognito" abre la página oficial de Cognito (Hosted UI) en una pestaña del navegador integrada (Custom Tabs)
2. Ahí, Cognito pide el usuario/contraseña (o el registro) — la app nunca ve esos datos
3. Cognito redirige de vuelta a la app con un código temporal (`unifinanzas://callback?code=...`)
4. `MainActivity.kt` detecta esa redirección
5. La app intercambia ese código por el token real, usando **PKCE** (`PkceUtil.kt`) — una verificación matemática que prueba que quien pide el token es la misma app que inició el login, sin necesitar ningún secreto guardado dentro del APK
6. El token se guarda en `TokenStore.kt` (usa DataStore, el reemplazo moderno de SharedPreferences)

## 2.4 — Por qué existe la pantalla de "¿cómo te llamas?"

El token de Cognito (`access_token`) no siempre trae tu nombre real como dato. Sin esto, el Dashboard te saludaría con tu `sub` (un UUID feo). La primera vez que entras, si no hay un nombre guardado en el dispositivo, se te pide una vez y se guarda localmente (`NameOnboardingScreen.kt` + `TokenStore.saveDisplayName()`) — no se manda al backend, es puramente para que la app se vea bien.

## 2.5 — Las pantallas principales

- **`DashboardScreen`** — trae en paralelo tu perfil, tus transacciones y tus metas, y calcula el balance sumando/restando en el propio `ViewModel` (el backend no tiene un endpoint de "resumen").
- **`TransactionsScreen`** — lista con filtros por categoría y por período (calculados también en el `ViewModel`, comparando fechas), crear/editar (mismo formulario, reutilizado, cambia de "Guardar" a "Actualizar"), eliminar con confirmación.
- **`GoalsScreen` / `GoalDetailScreen`** — como el backend no tiene un endpoint de "traer una sola meta", `GoalDetailViewModel` trae la lista completa y busca la que coincide con el id — una simplificación consciente, no un error.
- **`ContributeSheet`** — te deja elegir de un menú desplegable cuál de tus transacciones de tipo `INCOME` financia el aporte, calcando exactamente la regla de negocio del backend (sección 1.4).

## 2.6 — La ventana emergente reutilizable

`UniFinanzasDialog.kt` es un solo componente que envuelve cualquier formulario (nueva transacción, nueva meta, aportar) en una ventana centrada — en vez de tener tres implementaciones distintas de "hoja emergente", las tres pantallas reutilizan la misma.
