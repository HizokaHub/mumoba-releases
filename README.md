# MU MOBA — descargas (beta abierta)

Este repositorio **solo sirve para descargar el instalador** de MU MOBA. No contiene código ni archivos del servidor.

La beta está abierta: cualquiera puede descargar, crear su cuenta y jugar. El servidor funciona solo cuando el PC del administrador está encendido.

## Descarga

- **Instalador directo:** [MuMoba-Setup.exe](https://github.com/HizokaHub/mumoba-releases/releases/download/v0.1.0-beta/MuMoba-Setup.exe)
- **Página del release:** [v0.1.0-beta](https://github.com/HizokaHub/mumoba-releases/releases/tag/v0.1.0-beta)

Para comprobar que el archivo no se dañó en la descarga, compara su huella con la de `SHA256SUMS.txt`:

```powershell
Get-FileHash .\MuMoba-Setup.exe -Algorithm SHA256
```

## Instalación

1. Ejecuta `MuMoba-Setup.exe`. El instalador no está firmado digitalmente, así que Windows puede mostrar «Windows protegió tu PC»: toca **Más información** y luego **Ejecutar de todas formas**.
2. Acepta los permisos si pide instalar **ZeroTier** (la red que te conecta al servidor; el instalador la configura solo).
3. Crea tu cuenta en <http://172.27.71.8:8080> (solo abre con ZeroTier conectado).
4. Abre **MU MOBA** desde el acceso directo y entra con tu cuenta.
