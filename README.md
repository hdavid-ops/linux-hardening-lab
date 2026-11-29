# Laboratorio 01: Auditoría de Permisos y Hardening Básico en Linux

## Objetivo
Detectar archivos sensibles con permisos inseguros, localizar rastros ocultos, analizar eventos fallidos de acceso y restringir permisos en un directorio de aplicación simulado.

## Entorno de prueba
- **Sistema:** Alpine Linux (ejecutado en navegador vía JSLinux)
- **Usuario de práctica:** `root`

## Pasos realizados
1. Creación del entorno simulado en `/srv/app_segura`.
2. Inspección de archivos ocultos (`.nota_oculta`).
3. Búsqueda de archivos con permiso de escritura global (`-perm -0002`).
4. Filtrado de intentos de acceso fallidos (`LOGIN_FAIL`) en `auth.log`.
5. Endurecimiento de `db.env` aplicando `chmod 600`.

## Riesgo y mitigación
Un archivo de credenciales con permiso `777` permite lectura y modificación por cualquier usuario local. Cambiarlo a `600` limita el acceso únicamente al propietario (`root`).
