# 🥗 Puesto Frío — El Balneario

App de gestión de cocina en tiempo real. Funciona como PWA (se instala en el móvil sin App Store).

## ⚡ Configuración Firebase (obligatorio para sync)

Abre `index.html` en Cursor y busca `FIREBASE_CONFIG_PRECARGADA`. Rellena tus credenciales:

```js
const FIREBASE_CONFIG_PRECARGADA = {
  apiKey:            "TU_API_KEY",
  authDomain:        "TU_PROYECTO.firebaseapp.com",
  databaseURL:       "https://TU_PROYECTO-default-rtdb.firebaseio.com",
  projectId:         "TU_PROYECTO",
  storageBucket:     "TU_PROYECTO.appspot.com",
  messagingSenderId: "TU_SENDER_ID",
  appId:             "TU_APP_ID",
};
```

Las credenciales se obtienen en: https://console.firebase.google.com

## 📁 Archivos del proyecto

```
puesto-frio/
  index.html      ← La app completa
  manifest.json   ← Configuración PWA (nombre, icono, colores)
  sw.js           ← Service Worker (funciona offline)
  icon-192.png    ← Icono app móvil
  icon-512.png    ← Icono app móvil HD
  README.md       ← Este archivo
```

## 🚀 Deploy en GitHub Pages (gratis)

1. Sube esta carpeta a un repositorio de GitHub
2. Ve a **Settings → Pages**
3. En "Source" selecciona **main branch / root**
4. La app estará en: `https://TU_USUARIO.github.io/TU_REPO/`

## 📱 Instalar en el móvil

**Android:** Abre la URL en Chrome → menú (⋮) → "Añadir a pantalla de inicio"

**iPhone:** Abre la URL en Safari → compartir (□↑) → "Añadir a inicio"

## 👥 Usuarios por defecto

| Usuario | Contraseña  | Nombre |
|---------|-------------|--------|
| jefe1   | cocina1     | Carlos |
| jefe2   | cocina2     | María  |
| socio   | balneario   | Socio  |

Edítalos en `index.html` buscando `const USUARIOS`.
