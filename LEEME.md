# GPS Cam · Bethel

Webapp PWA dedicada a tomar fotos con sello de datos (estación, banda, GPS, fecha/hora)
y logo institucional según la banda. Solo cámara — sin registro ni login.

## 📦 Contenido

```
gpscam/
├── index.html         ← la aplicación
├── manifest.json      ← configuración PWA
├── sw.js              ← service worker (offline + instalable)
├── estaciones.json    ← LISTA DE ESTACIONES (editable)
└── icons/             ← iconos + logos (radio y canal en blanco)
```

## 🚀 Publicar en GitHub Pages

1. Sube la carpeta `gpscam` completa a tu repositorio.
2. Activa GitHub Pages (Settings → Pages → Deploy from branch).
3. Disponible en: `https://<usuario>.github.io/gpscam/`

## ✏️ Editar la lista de estaciones

Abre **`estaciones.json`** y edita el array. Formato:

```json
{
  "estaciones": ["NINGUNA", "LIMA", "CUSCO", "ACARI", "..."]
}
```

Guarda y sube el cambio. La app carga la lista actualizada al abrir
(con internet). No hay que tocar el código.

## 📱 Funciones

- **Cámara abierta por defecto** al entrar.
- **Estación** (desde JSON) + **Banda** (FM/VHF/UHF/TDT/AM, opcional) + **Nota**.
- **GPS automático** al tomar la foto.
- **Logo según banda:** FM/AM → Bethel Radio · VHF/UHF/TDT → logo del canal.
- **Descargar** (va a la carpeta Descargas) o **Compartir** (WhatsApp, galería,
  etc. mediante el menú nativo del celular).

## 🔄 Actualizar la app

Al cambiar el `index.html`, sube también el número de versión en `sw.js`
(`gpscam-v1` → `gpscam-v2`) para que los dispositivos descarguen lo nuevo.

## ⚠️ Nota técnica

La cámara y el GPS solo funcionan sobre HTTPS (GitHub Pages lo es) o en
`localhost`. En `file://` el navegador los bloquea.
