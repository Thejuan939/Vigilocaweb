# 📹 Vigilancia Local

Convierte tus **celulares Android y tu PC** en cámaras de vigilancia que se
ven en vivo desde cualquier otro dispositivo, **todo por tu red WiFi local**.
Sin internet, sin la nube, sin apps en las tiendas.

- 🎥 Varias cámaras a la vez (celulares y/o la webcam del PC).
- 🖥️ Visor en grilla desde celular o computador.
- ⚡ Video en vivo con **WebRTC** (baja latencia, directo dispositivo→dispositivo).
- 🔒 El video **nunca** sale de tu red local.
- 🔐 **HTTPS automático** (certificado generado solo) para que el navegador
  permita usar la cámara en la red local.
- 📲 Es una **PWA**: se abre en el navegador, se puede "instalar" como app.

---

## 🧩 ¿Cómo funciona?

Hay un pequeño **servidor de señalización** que solo ayuda a los dispositivos
a encontrarse al inicio. Una vez conectados, **el video viaja directo** entre
la cámara y el visor; el servidor ya no interviene en el video.

Ese servidor puede correr en **tu PC con Windows** o en **un celular con Termux**.
Tú eliges, con el mismo código.

```
   [ Servidor ]  ← PC (Windows) o celular (Termux)
        │  WiFi local
   ┌────┼─────────────┐
 📷cam  📷cam        🖥️/📱 visor
```

---

## ✅ Compatibilidad de dispositivos

La app usa **WebRTC** para el video en vivo. Lo que determina si funciona es
**la versión del navegador**, no tanto la de Android: un navegador moderno
instalado sobre un Android antiguo suele funcionar, mientras que un navegador
viejo no, aunque el Android sea más nuevo.

**Regla práctica:** usa un **navegador actualizado** (Chrome o Firefox
recientes). Si puedes actualizarlo desde la tienda, probablemente funcione.

| Dispositivo / navegador | ¿Funciona? | Nota |
|---|---|---|
| PC Windows 10 + Chrome/Edge/Firefox actual | ✅ Sí | Probado (como servidor y visor) |
| Android 8 + Chrome actualizado | ✅ Sí | Probado |
| Android 6 + Firefox 143 | ✅ Sí | **Probado** — lo más antiguo confirmado |
| Android 4.4.4 + Firefox 68 | ❌ No | Sin WebRTC usable; navegador no actualizable |

> 💡 El límite no es la antigüedad del teléfono, sino que **ya no puedas
> instalar un navegador moderno** en él. En Android 4.4.4 (KitKat) el navegador
> más alto disponible (Firefox 68) es demasiado viejo para WebRTC; por eso no
> funciona y no es algo que se pueda arreglar por software.

**Para reutilizar teléfonos viejos como cámara:** funcionan bien si admiten un
**Chrome o Firefox reciente** (en la práctica, desde Android 6 en adelante con
el navegador actualizado). Déjalos con la app abierta, la pantalla encendida y,
si es el servidor, con `termux-wake-lock` activo.

> Esta tabla refleja pruebas reales y se irá ampliando a medida que se
> confirmen más dispositivos/navegadores.

---

## 🚀 Opción A: servidor en el PC (Windows) — la más fácil

### Requisitos
1. Instala **Node.js LTS**: https://nodejs.org  (descarga, siguiente-siguiente).

### Encender el servidor
- **Doble clic** en `iniciar.bat`.
  (La primera vez instala dependencias solo; luego arranca directo.)
- La ventana te mostrará direcciones como:
  ```
  https://192.168.1.50:8443
  ```

### Usarlo
1. En cada dispositivo (misma WiFi) abre esa dirección en el navegador.
2. ⚠️ **La primera vez** verás un aviso de "sitio no seguro" (ver sección
   🔐 HTTPS más abajo). Toca **Avanzado → Continuar**. Es tu propia red, es
   seguro. Solo pasa la primera vez por dispositivo.
3. Elige el rol:
   - **📷 Ser cámara** → el dispositivo transmite su cámara.
   - **🖥️ Ver cámaras** → ves todas las cámaras en una grilla.
4. En el PC puedes usar `https://localhost:8443` y también ser cámara (webcam) o visor.

### Apagar el servidor
- Pulsa **Ctrl + C** en la ventana, o simplemente **ciérrala**.
- No queda nada corriendo en segundo plano. No arranca solo con Windows.

---

## 📱 Opción B: servidor en un celular con Termux — sin PC

Ideal cuando no quieres depender de un computador. Es más laborioso la primera
vez, pero luego arranca con un par de comandos.

### Paso 1 — Instalar Termux (una sola vez)
Instala **Termux desde F-Droid**, NO desde Google Play (la de Play está
desactualizada y sus repositorios fallan):
- F-Droid: https://f-droid.org
- o el APK oficial: https://github.com/termux/termux-app/releases

Si antes tenías el Termux de Google Play, **desinstálalo primero** (Play y
F-Droid lo firman distinto y chocan).

### Paso 2 — Actualizar Termux y sus repositorios
Abre Termux y ejecuta:
```bash
pkg update && pkg upgrade
```
Si `pkg upgrade` pregunta por archivos de configuración, acepta la opción por
defecto (pulsa Enter). Este paso evita errores del tipo
`library "libcrypto.so.X" not found` que aparecen cuando los paquetes quedan
desalineados.

> Si al instalar algo sale "no se encuentran los servidores" (no es tu
> internet, son los repositorios de Termux): ejecuta `termux-change-repo`,
> elige un mirror y repite `pkg update`.

### Paso 3 — Instalar Node.js y git
```bash
pkg install nodejs git
```
Comprueba que quedaron bien:
```bash
node --version
git --version
```
Si `git` diera el error de `libcrypto`, reinstala y prueba de nuevo:
```bash
pkg reinstall openssl git
```

### Paso 4 — Descargar el proyecto
**Opción recomendada — clonar el repositorio:**
```bash
git clone https://github.com/Thejuan939/Vigilocaweb.git
cd Vigilocaweb
```
Más adelante, para actualizar a la última versión:
```bash
cd Vigilocaweb
git pull
```

**Alternativa sin git — descargar el ZIP** (útil si `git` sigue fallando):
```bash
pkg install wget unzip
wget https://github.com/Thejuan939/Vigilocaweb/archive/refs/heads/main.zip
unzip main.zip
cd Vigilocaweb-main
```

### Paso 5 — Instalar dependencias y arrancar
```bash
npm install          # solo la primera vez
termux-wake-lock     # evita que Android suspenda el servidor con la pantalla apagada
node server.js
```
Termux mostrará la dirección (ej. `https://192.168.1.77:8443`). Ábrela en los
demás dispositivos de la misma WiFi y acepta el aviso de "sitio no seguro" la
primera vez (ver sección 🔐 HTTPS).

### Arranques siguientes (resumen)
Una vez hecho todo lo anterior, cada vez que quieras el servidor:
```bash
cd Vigilocaweb        # (o Vigilocaweb-main si usaste el ZIP)
termux-wake-lock
node server.js
```

### Apagar el servidor
- **Ctrl + C** en Termux, o cierra la app.

> 💡 El `home` de Termux es `~`. Trabaja ahí (donde clonaste el repo), no dentro
> de `~/storage`, para evitar problemas de permisos.

---

## 🎛️ Funciones del modo cámara
- Cambiar entre cámara frontal y trasera (**🔄 Girar**).
- Encender la **🔦 linterna** (si el dispositivo lo permite).
- Ponerle un **nombre** a cada cámara (aparece en el visor).
- Cuenta de visores conectados.
- 🏃 **Detección de movimiento** (ver abajo).
- ⏺️ **Grabación** manual y automática (ver abajo).

## 🏃 Detección de movimiento y grabación

Estas funciones viven en la **cámara**, así que **graban aunque nadie esté mirando**.

### Cómo funciona
- La cámara analiza su propio video comparando fotogramas: si cambia un
  porcentaje de la imagen, considera que **hay movimiento**.
- Al detectar movimiento, **graba un clip automáticamente**:
  - Incluye ~3 segundos **previos** al movimiento (buffer de pre-grabación),
    para no perder el inicio de la acción.
  - Sigue grabando mientras haya movimiento **+ 5 segundos de margen**.
- Los clips se guardan **dentro de la app, en el teléfono-cámara** (IndexedDB).
  Persisten aunque cierres el navegador.

### Controles (modo cámara)
- **Interruptor “Detección de movimiento”**: actívalo para empezar a vigilar.
  Aparece una barra que muestra el nivel de movimiento en tiempo real y, al
  detectarlo, un borde rojo + estado “¡Movimiento detectado!”.
- **Sensibilidad** (1–100): más alta = detecta movimientos más sutiles.
  Si tienes falsas alarmas (sombras, cambios de luz), **bájala**.
- **⏺ Grabar**: graba manualmente cuando quieras (sin depender del movimiento).
- **🎞️ Clips**: abre la **galería** de grabaciones.

### Galería de grabaciones
- Lista todos los clips guardados (nombre, fecha, duración, tamaño y si fue
  por **movimiento** o **manual**).
- Toca un clip para **reproducirlo**.
- Desde el reproductor: **⬇️ Descargar** (lo baja como `.webm` a Descargas) o
  **🗑️ Borrar**.
- **Borrar todo** para liberar espacio.

### ⚠️ Límites importantes (son del navegador, no del código)
- **Pantalla encendida**: para que la grabación no se pause, la app usa
  *Wake Lock* para mantener la pantalla activa. Mantén la PWA en **primer
  plano** en el teléfono-cámara. Si el navegador manda la pestaña a segundo
  plano, puede pausar la captura.
- **Almacenamiento**: los clips se guardan en el navegador (IndexedDB). El
  espacio depende del dispositivo (de cientos de MB a varios GB). Revisa el
  uso en la galería y borra clips viejos cuando haga falta.
- Para vigilancia **24/7 real en segundo plano** o guardado directo a la
  galería del sistema, se necesitaría una **app nativa** (fuera del alcance de
  una PWA). Esta versión cubre muy bien sesiones de vigilancia con el teléfono
  dedicado y la pantalla encendida.

## 🖥️ Funciones del visor
- Grilla automática con todas las cámaras disponibles.
- Se actualiza sola cuando entra o sale una cámara.
- **Pantalla completa** por cámara (botón ⛶).
- 🔔 **Alertas de movimiento** (ver abajo).

## 🔔 Alertas de movimiento en el visor

Cuando una cámara (con detección activada) detecta movimiento, **avisa al
visor en tiempo real** a través del canal de señalización. El visor reacciona:

- 🔴 **Resalta el recuadro** de esa cámara (borde rojo + etiqueta “Movimiento”)
  y muestra la **hora** del último movimiento.
- 📢 Muestra un **banner** arriba indicando qué cámara y a qué hora.
- 🔊 **Sonido de alerta** (si lo activas con el botón 🔕/🔔 de la barra).
- 🔔 **Notificación del navegador** (si la activas con el botón 🔔), útil cuando
  el visor está minimizado o en otra pestaña.

### Controles (barra del visor)
- **🔕 / 🔔 Sonido**: actívalo tocándolo una vez (los navegadores exigen una
  interacción del usuario antes de permitir audio). El sonido se genera sin
  archivos (Web Audio).
- **🔔 Notificaciones**: pide permiso al navegador. Solo notifica cuando la
  pestaña **no** está visible (para no duplicar el aviso que ya ves en pantalla).

### Anti-spam
Si una cámara detecta movimiento continuo, el visor **no te bombardea**: el
sonido y la notificación se repiten como máximo **una vez cada 15 s por
cámara**. El resaltado visual sí sigue el movimiento en vivo.

> Requiere que la cámara tenga la **detección de movimiento activada**. Si una
> cámara no la tiene encendida, simplemente no emite alertas.

---

## ❓ Problemas comunes

**No veo ninguna cámara en el visor**
- Verifica que todos los dispositivos estén en la **misma red WiFi**.
- Que la cámara haya dado **permiso de cámara** en el navegador.
- Algunas redes WiFi públicas aíslan los dispositivos entre sí ("AP isolation").
  Usa tu WiFi de casa o un punto de acceso propio.

**Una cámara se queda en "Reconectando…"**
- El visor ahora **reconecta automáticamente** cuando una conexión se cae
  (típico en hotspots de celular con señal variable): espera un momento por si
  se recupera sola y, si no, rehace la conexión con reintentos (1s, 2s, … hasta
  5s). El recuadro muestra "Reconectando… (intento N)" mientras lo hace y vuelve
  solo al recuperarse.
- Si aun así no vuelve: revisa la señal del hotspot, que el celular-cámara no
  tenga la pantalla bloqueada/app en segundo plano, y que el servidor siga
  encendido. Como último recurso, recarga la página del visor.

**El navegador no me deja usar la cámara / me sale "sitio no seguro"**
- Es el comportamiento normal del certificado autofirmado. Mira la sección
  **🔐 HTTPS y el aviso de seguridad** justo abajo.
- Asegúrate de entrar por **`https://`** (no `http://`). Si entras por `http`,
  el servidor te redirige automáticamente a `https`.

**Quiero cambiar el puerto**
- Define la variable `PORT` antes de arrancar (HTTPS):
  - Windows (PowerShell): `$env:PORT=9443; node server.js`
  - Termux/Linux: `PORT=9443 node server.js`
- El redirect HTTP usa `PORT - 1` por defecto (ajústalo con `HTTP_PORT`).

---

## 🔐 HTTPS y el aviso de seguridad

Por seguridad, los navegadores solo dan acceso a la cámara en **contextos
seguros** (`https://` o `localhost`). Por eso el servidor usa **HTTPS**.

Como no hay un dominio público ni una autoridad certificadora, el servidor
**genera un certificado autofirmado automáticamente** la primera vez (no
tienes que instalar nada; ni siquiera OpenSSL). El certificado cubre
`localhost` y las **IPs locales** de tu equipo, y se guarda en `./certs`
para reutilizarse.

### El aviso "La conexión no es privada" / "Sitio no seguro"
Es **normal y esperado** con certificados autofirmados. Al ser **tu propia
red local**, es seguro continuar. Una vez por dispositivo:

- **Chrome / Edge (Android y PC):** toca **Configuración avanzada** →
  **Continuar a … (no seguro)**. (En algunas versiones de Chrome, si no
  aparece el enlace, escribe `thisisunsafe` con el aviso en pantalla.)
- **Firefox:** **Avanzado** → **Aceptar el riesgo y continuar**.

Después de aceptarlo, la cámara funciona con normalidad.

### ¿Quieres evitar el aviso por completo? (opcional, avanzado)
Puedes usar **[mkcert](https://github.com/FiloSottile/mkcert)** para crear un
certificado de confianza local:
1. Instala mkcert y ejecuta `mkcert -install` una vez en el PC.
2. Genera el certificado para tus IPs:
   `mkcert -key-file certs/key.pem -cert-file certs/cert.pem localhost 127.0.0.1 192.168.1.50`
3. Arranca el servidor: detecta y usa esos `certs/` sin regenerarlos.

(En los celulares tendrías que instalar la CA raíz de mkcert para que
desaparezca el aviso ahí también. Para uso casero, aceptar el aviso una vez
suele ser más que suficiente.)

### Forzar HTTP sin TLS (no recomendado)
Si por algún motivo necesitas HTTP plano: `NO_HTTPS=1 node server.js`.
Pero entonces la cámara solo funcionará en `localhost`, no en las IPs de red.

---

## 📁 Estructura del proyecto

```
.
├── server.js              # Servidor HTTPS + señalización WebRTC (Windows/Termux)
├── cert.js                # Genera/reutiliza el certificado HTTPS autofirmado
├── package.json
├── iniciar.bat            # Doble clic para arrancar en Windows
├── README.md
├── certs/                 # Certificado autogenerado (no se versiona)
└── public/                # La PWA (lo que se abre en el navegador)
    ├── index.html
    ├── styles.css
    ├── app.js             # Lógica de cámara, visor y WebRTC
    ├── motion.js          # Detección de movimiento + grabación
    ├── storage.js         # Almacenamiento de clips (IndexedDB)
    ├── alerts.js          # Sonido + notificaciones de alerta (visor)
    ├── sw.js              # Service worker (PWA)
    ├── manifest.webmanifest
    └── icon.svg
```

---

Hecho para funcionar en tu red local. 🏠📡
