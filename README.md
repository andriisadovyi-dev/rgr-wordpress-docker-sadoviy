# RGR: WordPress + MySQL + Nginx (SSL) in Docker
Виконав: Садовий (варіант: `sadoviy-ubuntu.local`).
Стек сервісів розгорнуто у середовищі Docker Compose:
- `mysql:8.0` — база даних WordPress
- `wordpress:latest` — CMS WordPress
- `nginx:alpine` — зворотний проксі-сервер із підтримкою HTTPS (SSL)
