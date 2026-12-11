# MU MOBA — descargas (beta cerrada)

Este repositorio **solo sirve para descargar el instalador** de MU MOBA. No contiene código ni archivos del servidor.

La beta es **cerrada**: es solo para testers invitados. Si no recibiste una invitación, no necesitas nada de aquí.

## Descarga

Ve a la sección **[Releases](../../releases/latest)** y baja `MuMoba-Setup.exe`.

Para comprobar que el archivo no se dañó en la descarga, compara su huella con la de `SHA256SUMS.txt`:

```powershell
Get-FileHash .\MuMoba-Setup.exe -Algorithm SHA256
```

## Instalación

El instalador no está firmado digitalmente, así que Windows puede mostrar «Windows protegió tu PC». Toca **Más información** y luego **Ejecutar de todas formas**. Las instrucciones completas te las envía el administrador por mensaje.
