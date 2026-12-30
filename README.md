# Habits2.0 — versión GitHub/PWA

App instalable (PWA) local-first: cada dispositivo guarda su propio avance en su navegador (localStorage + caché del service worker). Sin backend, sin cuentas, sin sincronización entre dispositivos.

## Instalar
- **iPhone (Safari):** abrir la URL → Compartir → «Añadir a pantalla de inicio».
- **Chrome (Android/Mac/PC):** abrir la URL → menú ⋮ → «Instalar aplicación» / «Guardar y compartir → Instalar».

Tras la primera carga funciona offline.

## Límites honestos
- El avance es por dispositivo y por navegador: iPhone, Chrome y Safari llevan avances separados.
- Borrar caché/datos del sitio borra el avance. Usa «Exportar respaldo» en la pestaña Hábitos.
- No sincroniza entre dispositivos (eso sería otra versión con cuentas/nube).
