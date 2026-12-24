# Plano Carlos III (Android)

## 1. Subir el proyecto
Crea un repositorio público y sube el contenido de esta carpeta a la rama `main`.
Si la carpeta `.github` no sube (suele estar oculta), usa **Add file → Create new file**, escribe `.github/workflows/apk.yml` como nombre y pega su contenido.

## 2. Primera prueba
En la pestaña **Actions** abre «Compilar APK». Al terminar, descarga **apk** (es un ZIP).
Sin clave sale un APK de **PRUEBA**: sirve para ver que todo funciona, pero no anotes registros reales en él, porque habrá que desinstalarlo.

## 3. Crear la clave (una sola vez)
En una computadora con Java, o en Android con Termux (`pkg install openjdk-17`):

    keytool -genkeypair -keystore clave.jks -storetype PKCS12 -alias plano -keyalg RSA -keysize 2048 -validity 10000 -dname "CN=Plano"

Pide una contraseña: usa una larga. Luego convierte la clave a texto.

Linux o Termux:

    base64 -w0 clave.jks > clave.txt

Windows (PowerShell, en la misma carpeta):

    [Convert]::ToBase64String([IO.File]::ReadAllBytes("$PWD\clave.jks")) | Set-Clipboard

## 4. Guardarla en GitHub
**Settings → Secrets and variables → Actions → New repository secret**

- `CLAVE_BASE64`: el texto del paso anterior
- `CLAVE_PASSWORD`: la contraseña

Guarda `clave.jks` y la contraseña en un lugar seguro. **Nunca las subas al repositorio.**

## 5. Compilar la versión definitiva
**Actions → Compilar APK → Run workflow**. Para futuras funciones, cambia `www/index.html` y se compila solo.

## Pasar tus registros
En el plano del navegador: lupa → **Copia de seguridad** → Copiar. En la app, pega y restaura.
