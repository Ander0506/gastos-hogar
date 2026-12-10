# Gastos del hogar

Mini-app (PWA) para llevar los gastos mensuales de un hogar: panel con gráficas, registro del mes y configuración de categorías, metas y presupuestos. Funciona en PC y celular, y se puede instalar como app.

**Este repositorio no contiene datos.** La app inicia sesión con una cuenta de Microsoft y lee o guarda el archivo `gastos-hogar.json` directamente en la carpeta de OneDrive de quien la usa (vía Microsoft Graph). Nada pasa por otro servidor.

- Un solo archivo `index.html`, sin dependencias externas.
- Inicio de sesión: OAuth 2.0 con PKCE (aplicación de página única registrada en Microsoft Entra).
- Sin conexión: el service worker guarda la app y la última copia de los datos; los cambios se suben al volver la señal.
- Respaldos diarios en la carpeta `respaldos/` de OneDrive.

El código fuente y el armado (`build-pwa.js`) se mantienen fuera de este repositorio; aquí solo se publica el resultado.
