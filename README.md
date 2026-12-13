# Marea 🌊

Temporizador de enfoque donde el agua sube por la pantalla a medida que avanza tu sesión, hasta llenarla cuando terminás. Un solo `index.html`, sin dependencias ni build.

## Qué hace

- Elegís 15, 25 o 50 minutos.
- Escribís en qué te vas a concentrar.
- El agua sube mientras pasa el tiempo.
- Cuenta cuántas mareas completaste (se guarda en tu navegador).
- Respeta el modo oscuro y la opción de reducir animaciones.

## Usarla

Abrí `index.html` en el navegador.

## Publicarla con GitHub Pages

En **Settings → Pages** elegí **Source: GitHub Actions**. Con cada push a `main` se publica sola en `https://TU-USUARIO.github.io/marea/`.

## Obtener el APK (Android)

GitHub lo construye solo, sin instalar nada en tu computadora:

1. Subí el repositorio a GitHub (rama `main`).
2. En la pestaña **Actions**, esperá a que termine **Construir APK** (unos 5 a 10 minutos).
3. Abrí esa ejecución y bajá `Marea.apk` desde **Artifacts**.

Para publicarlo en **Releases**: `git tag v1.0.0 && git push origin v1.0.0`.

Es un APK de depuración, así que se instala directo, aunque el celular te va a pedir permitir apps de orígenes desconocidos.

## Licencia

MIT. Ver [LICENSE](LICENSE).
