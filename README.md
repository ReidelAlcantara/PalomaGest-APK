# 🕊️ PalomaGest — APK para Android

App Android oficial de **PalomaGest**, la gestión integral de palomares.
La APK envuelve la web app (Next.js) con Capacitor y se conecta a la misma
API en la nube: tu cuenta y tus datos están sincronizados entre web, PWA y Android.

## 📥 Descargar

| Versión | APK | Android mínimo |
|---------|-----|----------------|
| **v4.8.3** (actual) | [PalomaGest-v4.8.3.apk](https://github.com/ReidelAlcantara/PalomaGest-APK/releases/download/v4.8.3/PalomaGest-v4.8.3.apk) | 7.0 (API 24) |
| v4.8.2 | [PalomaGest-v4.8.2.apk](https://github.com/ReidelAlcantara/PalomaGest-APK/releases/download/v4.8.2/PalomaGest-v4.8.2.apk) | 7.0 (API 24) |
| v4.8.1 | [PalomaGest-v4.8.1.apk](https://github.com/ReidelAlcantara/PalomaGest-APK/releases/download/v4.8.1/PalomaGest-v4.8.1.apk) | 7.0 (API 24) |
| v4.2.0 | [PalomaGest-v4.2.0.apk](https://github.com/ReidelAlcantara/PalomaGest-APK/releases/download/v4.2.0/PalomaGest-v4.2.0.apk) | 7.0 (API 24) |
| v4.0.0 | [PalomaGest-v4.0.0.apk](https://github.com/ReidelAlcantara/PalomaGest-APK/releases/download/v4.0.0/PalomaGest-v4.0.0.apk) | 7.0 (API 24) |
| v3.10.0 | [Release v3.10.0](https://github.com/ReidelAlcantara/PalomaGest-APK/releases/tag/v3.10.0) | 7.0 (API 24) |
| v3.9.0 | [Release v3.9.0](https://github.com/ReidelAlcantara/PalomaGest-APK/releases/tag/v3.9.0) | 7.0 (API 24) |
| v3.8.0 | [Release v3.8.0](https://github.com/ReidelAlcantara/PalomaGest-APK/releases/tag/v3.8.0) | 7.0 (API 24) |
| v3.7.0 | [Release v3.7.0](https://github.com/ReidelAlcantara/PalomaGest-APK/releases/tag/v3.7.0) | 7.0 (API 24) |
| v3.6.2 | [Release v3.6.2](https://github.com/ReidelAlcantara/PalomaGest-APK/releases/tag/v3.6.2) | 7.0 (API 24) |
| v3.5.3 | [Release v3.5.3](https://github.com/ReidelAlcantara/PalomaGest-APK/releases/tag/v3.5.3) | 7.0 (API 24) |

> 💡 Enlace siempre actualizado a la última versión:
> https://github.com/ReidelAlcantara/PalomaGest-APK/releases/latest

> ⚠️ **La v4.8.1 usa una firma nueva** (huella `2F:16:CA:7B:…:7F:2A`): si tienes la 4.2.0
> o anterior, **desinstálala antes** de instalar esta — Android no permite cambiar de firma
> con una actualización. Tus datos están en la nube: al entrar con la misma cuenta
> (Telegram o Google) recuperas todo tu palomar. Desde la 4.8.1 en adelante, las
> actualizaciones vuelven a ser directas e in-app.

## 📲 Instalación

1. Descarga el APK desde el enlace de arriba (desde tu teléfono).
2. Abre el archivo descargado. Android pedirá permiso para **instalar apps de fuentes desconocidas** — actívalo para tu navegador o gestor de archivos.
3. Instala y abre **PalomaGest**.
4. Inicia sesión con **Telegram o Google** (el login por email se retiró; si tu cuenta era de correo, entra con Google usando el mismo correo y se vincula sola). La app es **gratis para siempre** con límites generosos; el Pro opcional cuesta 4 USD al año.

> La app Android usa el mismo backend que https://gestiondepalomares.cu — no es necesario volver a registrarse si ya tienes cuenta.

## ✨ Novedades v4.8.2

- 🤖 **Releases automáticas**: primera versión compilada y publicada por CI sin pasos manuales — al subir la versión, el pipeline compila, firma, verifica (huella del certificado, versionCode, zipalign) y publica
- 🔐 **Misma firma que la 4.8.1**: la actualización llega in-app directamente (sin desinstalar), con verificación SHA-256 del asset
- 📋 Todo lo de la 4.8.1 incluido: **freemium real** (gratis para siempre), **Pro a 4 USD al año** al cambio en cada plataforma, activación manual desde el bot, autenticación por plataforma y el fix crítico del login de Telegram

Historial completo: [CHANGELOG-APK.md](./CHANGELOG-APK.md)

## 🔐 Firmas y confianza

- APK firmada (esquema v2, APK Signature Scheme v2) con la keystore propia del proyecto, renovada en la 4.8.1 (la anterior quedó expuesta y se retiró)
- Huella del certificado (SHA-256): `2F:16:CA:7B:56:53:0A:75:AF:6B:2C:5F:01:1F:04:FA:96:C5:D7:14:EB:F4:13:84:AE:E5:A0:04:92:EE:7F:2A`
- Package: `com.ada.palomagest.com` · versionCode 40802 · versionName 4.8.2 · Android 7.0+ (API 24)
- ⚠️ Viniendo de la 4.2.0 o anterior hay que desinstalar y reinstalar (cambio de firma); desde la 4.8.1 en adelante las actualizaciones son directas e in-app

## 🛠️ Compilar desde el código

El código fuente vive en el repo principal
[ReidelAlcantara/Gestion-De-Palomares-Web-Telegram-Escritorio](https://github.com/ReidelAlcantara/Gestion-De-Palomares-Web-Telegram-Escritorio)
(scripts `mobile:build`, `mobile:sync` y proyecto Android con Capacitor 8).

## 🤖 Publicación automática desde CI

Desde la v4.8.2, cada subida de versión publica la release **sin pasos manuales**:
el workflow [`.github/workflows/release-apk.yml`](./.github/workflows/release-apk.yml)
compila la APK firmada y la publica en este repo usando el `GITHUB_TOKEN` efímero
de Actions. El repo principal es **privado**, así que el pipeline lo clona con una
**deploy key SSH de solo lectura** (`SOURCE_DEPLOY_KEY`) — sin PATs personales que
puedan vencer o revocarse: la deploy key no expira y se revoca de forma aislada en
*Settings → Deploy keys* del repo principal.

**Cómo publicar una versión nueva:**

1. Sube la versión en el **repo principal** (`android/app/build.gradle` → `versionName`
   + `versionCode`, y `src/lib/version.ts`). El `versionCode` debe cumplir la regla
   `major·10000 + minor·100 + patch` (p. ej. 4.8.2 → `40802`).
2. Edita [`VERSION`](./VERSION) en este repo con la misma versión (añade también la
   entrada a [CHANGELOG-APK.md](./CHANGELOG-APK.md) para las notas de la release) y haz push.
3. El workflow se dispara solo: clona el repo principal, valida la sincronía de versión,
   compila el bundle web estático (`mobile:build`), sincroniza Capacitor (`cap sync`),
   firma con la keystore v2 (desde GitHub Secrets), **verifica la huella del certificado
   `2F:16:CA:…:7F:2A`**, y publica la release `v{X.Y.Z}` con el asset
   `PalomaGest-v{X.Y.Z}.apk` y las notas del changelog.
4. La app instalada la detecta en ≤5 min vía `/api/release` y ofrece la
   actualización in-app (con verificación SHA-256 del asset).

**Detalles:**

- También puede lanzarse manualmente desde la pestaña *Actions* (input de versión +
  opción `force` para re-publicar una release existente).
- Es **idempotente**: si la release ya existe, termina en verde sin compilar.
- Si el repo principal no está todavía en esa versión, falla con un error claro
  (imposible publicar una APK desalineada).
- Secrets requeridos (ya configurados): `SOURCE_DEPLOY_KEY` (deploy key de solo
  lectura del repo principal), `KEYSTORE_BASE64`, `KEYSTORE_STORE_PASSWORD`,
  `KEYSTORE_KEY_ALIAS`, `KEYSTORE_KEY_PASSWORD`, `NEXT_PUBLIC_GOOGLE_CLIENT_ID`,
  `NEXT_PUBLIC_SENTRY_DSN`. Opcionales: `TELEGRAM_BOT_TOKEN` + `ADMIN_TELEGRAM_ID`
  (alerta de fallos por Telegram, igual que el CI del repo principal) y `RELEASE_PAT`
  (si quieres que la release quede a tu nombre en vez de `github-actions[bot]`).
