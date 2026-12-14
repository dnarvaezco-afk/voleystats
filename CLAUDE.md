# VoleyStats

App de un solo HTML (PWA) para estadísticas de voleibol en vivo, con dictado por voz.
Publicada en GitHub Pages: https://dnarvaezco-afk.github.io/voleystats/ (repo dnarvaezco-afk/voleystats; se publica al hacer push a main).

## Bitácora
- 14 dic 2026: la voz no funcionó en iPad ni iPhone 15 (abierta en Chrome). Causa: modo continuo (falla en iOS)
  y errores silenciados (solo avisaba "permiso denegado"). Arreglo: en iOS frase por frase con reinicio
  automático, mensajes claros para cada error (dictado desactivado, ícono de inicio, sin internet, etc.)
  y caché del service worker a v3. Cambio en local; publicar solo con OK de David.
