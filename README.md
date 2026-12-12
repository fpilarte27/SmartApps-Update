# SmartApps Update

Repositorio público de instaladores y canales de actualización de las aplicaciones SmartApps.

## Canales estables

| Aplicación | Etiqueta de publicación |
| --- | --- |
| SmartFix | `smartfix-latest` |
| Smart Kids Boutique | `smartkids-latest` |
| Smart Print para Windows | `smartprint-windows-latest` |
| Smart Print para Android | `smartprint-android-latest` |
| SmartVentas para Android | `smartventas-android-latest` |

Cada canal conserva una publicación estable con los instaladores de la versión vigente. El canal de SmartVentas Android publica el APK firmado, su suma SHA-256 y un manifiesto `latest.json` que consulta la aplicación para detectar actualizaciones. Android mostrará el instalador del sistema y la persona debe confirmar la instalación.

Las claves privadas de firma no se guardan en este repositorio público.
