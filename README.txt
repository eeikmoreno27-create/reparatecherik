FixLink - Instrucciones rápidas

1) Qué contiene
- admin.html — Panel técnico (usa este archivo para gestionar reparaciones).
- client.html — Vista pública que recibe el cliente por link.
- style.css — Estilos responsive.
- firebase.js — Tu configuración de Firebase (ya incluida).
- scripts/admin.js — Lógica del panel técnico.
- scripts/client.js — Lógica del cliente (chat).

2) Cambiar ADMIN_CODE (opcional)
Abre firebase.js y modifica export const ADMIN_CODE = 'erik2025'; por el código que quieras.

3) Publicar en GitHub Pages
- Crea un repositorio nuevo y sube todos los archivos (arrastrando el contenido del ZIP).
- En Settings → Pages, selecciona Branch: main y Folder: / (root). Guarda.
- Abre: https://<tu-usuario>.github.io/<tu-repo>/admin.html para acceder al panel técnico.

4) Probar
- En admin.html introduce el código técnico y crea un ticket.
- Copia el link que se genera y ábrelo (client.html?id=...).
- El cliente puede enviar mensajes y ver actualizaciones en tiempo real.

5) Notas
- Firestore está en modo prueba por defecto (si lo configuraste así). Para producción deberías ajustar reglas.
- Las imágenes se guardan como base64 dentro de los documentos; si subes muchas imágenes, considera usar Firebase Storage.

