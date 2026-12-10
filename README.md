# Hermanos Pozo · Facturación

Web estática preparada para desplegarse en Netlify o GitHub Pages. No necesita servidor ni base de datos.

## Acceso

En el primer uso, cada navegador permite crear un usuario y una contraseña. La contraseña se guarda como una derivación PBKDF2 en el almacenamiento local del navegador; no se comparte entre dispositivos y no requiere base de datos. Las facturas también se guardan localmente.

Este acceso protege el uso casual en ese navegador, pero una web estática no puede mantener contenido privado frente a quien inspeccione el código o los datos del navegador. Para autenticación centralizada y protección de datos reales hace falta un servicio de autenticación y backend.

## Publicar en Netlify

1. Sube estos archivos a un repositorio de GitHub.
2. En Netlify selecciona **Add new site → Import an existing project**.
3. Elige el repositorio y deja el comando de build vacío; la carpeta de publicación es la raíz (`.`).

