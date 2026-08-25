# App-golf

**Paco's Invitacional 2026** — app de torneo de golf en un solo archivo HTML.

Sin build ni dependencias: abre `index.html` en el navegador (o publícalo con GitHub Pages).

## Características

- Registro de jugadores, parejas y tarjetas por hoyo
- Sincronización opcional vía Firebase Realtime Database (REST)
- Asistente con la API de Claude (la clave se introduce en la app, no se guarda en el repo)
- Diseño para móvil, instalable como app en iOS

## Configuración

La sincronización y la IA están desactivadas hasta que las configures desde la propia app:

| Ajuste | Dónde |
|---|---|
| URL de Firebase RTDB | pantalla de sincronización |
| Token del torneo | pantalla de sincronización |
| Clave de API de Claude (`sk-ant-…`) | pantalla de IA |

No incluyas tokens ni claves en el archivo antes de subirlo: el repositorio es público.
