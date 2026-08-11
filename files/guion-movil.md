# Guion — Explicación y demo de la app móvil

Antes de empezar: backend corriendo (`docker compose up`), emulador de Android abierto con la app ya instalada, pero **sin sesión iniciada** (para poder mostrar el login completo). Si ya la probaste antes, cierra sesión desde el Dashboard antes de empezar la demo.

---

## 1. Introducción

> "Esta es la app móvil nativa de UniFinanzas — Android, escrita en Kotlin con Jetpack Compose, el toolkit moderno de interfaces de Google. No es un envoltorio de la web, consume la misma API que les acabo de mostrar en Postman."

## 2. Login — el punto más particular de la app

Abre la app, muestra la pantalla de login.

> "Noten que no hay campos de usuario y contraseña aquí. Esta app nunca ve tu contraseña."

Toca **"Continuar con Cognito"**.

> "Esto abre la pantalla oficial de AWS Cognito, en una pestaña integrada del navegador. Aquí es Cognito quien recibe la contraseña directamente — la app solo espera a que termine."

Inicia sesión con un usuario de prueba en la pantalla de Cognito.

> "Al terminar, Cognito me redirige de vuelta a la app con un código temporal, que la app intercambia por el token real usando PKCE — el estándar de seguridad para apps móviles sin secretos guardados adentro del APK."

## 3. Onboarding de nombre (solo la primera vez)

Si es la primera sesión en ese dispositivo, aparecerá la pantalla de nombre.

> "El token de Cognito no siempre trae tu nombre real como dato — así que, solo la primera vez, la app te lo pide y lo guarda en el propio dispositivo. Es lo que evita que el Dashboard te salude con un identificador feo en vez de tu nombre."

## 4. Dashboard

> "Aquí veo mi balance, mis ingresos y gastos totales, y mis metas activas con su progreso. Este resumen no viene de un endpoint especial del backend — la app trae las transacciones y las metas por separado, y calcula el balance aquí mismo."

## 5. Transacciones

Ve a la pestaña **Movimientos**.

> "Puedo filtrar por categoría y por período." (toca un par de chips para mostrarlo)

Toca el botón **+**.

> "Para crear una transacción, la categoría no es texto libre — son opciones controladas, y cambian según si elijo Gasto o Ingreso."

Crea una transacción de tipo **INCOME** (la vas a necesitar para el aporte del siguiente paso).

> "Y si toco una transacción existente, la puedo editar con el mismo formulario — reutilizado, no duplicado."

(Opcional) Muestra el borrado:
> "Al eliminar, primero pide confirmación — no se borra con un solo toque por accidente."

## 6. Metas y aportes

Ve a la pestaña **Metas**, crea una meta nueva o entra a una existente.

> "Aquí está la misma lógica de negocio que expliqué en el backend: para aportar a una meta, elijo de cuál de mis transacciones de ingreso sale el dinero."

Toca el botón **+** dentro del detalle de una meta, selecciona la transacción de ingreso que creaste, aporta un monto.

> "La app no deja que aporte más de lo disponible, ni que la meta se pase de su objetivo — exactamente las mismas reglas que ya vimos rechazando peticiones en Postman, aquí aplicadas en la interfaz."

Muestra el historial de aportes debajo.

## 7. Cierre

> "Eso es la app móvil: mismo backend, misma seguridad, misma lógica de negocio, con una interfaz nativa pensada para que un estudiante realmente la use en el día a día."

---

### Si algo falla en vivo

- **La pestaña de Cognito no abre:** revisa que el emulador tenga internet real (no solo la red de Docker).
- **"No se pudo conectar con el servidor":** el backend no está corriendo, o la URL apunta mal — confirma `docker compose ps` en otra ventana antes de la demo.
- **Vuelve a pedir el nombre cada vez:** es porque cerraste sesión (logout) la vez anterior, lo cual borra el nombre guardado — es el comportamiento esperado, no un error.
