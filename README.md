# VoltCast Site

Sitio web de VoltCast, publicado en Firebase Hosting: https://voltcast-tp1-2026.web.app

- `index.html`: portada, con enlaces a la política de privacidad y a la guía de usuario.
- `privacy.html`: política de privacidad (español / inglés).
- `user-guide/`: guía de usuario por perfil (Ingeniero de Planta y Supervisor), imprimible como PDF desde el navegador.

Publicar: cada push a `main` despliega solo (`.github/workflows/deploy.yml`, necesita el secret `FIREBASE_SERVICE_ACCOUNT_JSON`). A mano:

```
firebase deploy --only hosting
```
