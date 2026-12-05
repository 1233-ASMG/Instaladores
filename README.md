# Instaladores URVICOD

Descargas oficiales de los programas de escritorio de URVICOD para Windows.
Este repositorio solo guarda los instaladores; el código de cada programa vive en su propio repositorio privado.

| Programa | Última versión | Descarga directa |
|---|---|---|
| DalmatianCount MYR (contabilidad) | 0.1.0 | [DalmatianCount.MYR.Setup.0.1.0.exe](https://github.com/1233-ASMG/Instaladores/releases/download/dalmatiancount-v0.1.0/DalmatianCount.MYR.Setup.0.1.0.exe) |
| MR SmartParking (parqueaderos) | 0.5.0 | [MR_SMARTPARKING_Setup_0.5.0.exe](https://github.com/1233-ASMG/Instaladores/releases/download/smartparking-v0.5.0/MR_SMARTPARKING_Setup_0.5.0.exe) |

Todas las versiones están en la pestaña **Releases**. Cada release se llama `<programa>-v<versión>`.

## Activar el programa

1. Instala y abre el programa. La primera vez muestra el **ID de este equipo**.
2. Envía ese ID a URVICOD. Con él se genera tu licencia en el portal de licencias.
3. Pega la licencia en el programa (DalmatianCount: archivo `.lic`; SmartParking: texto de la licencia).
4. Listo: la licencia es perpetua para ese equipo y no se vuelve a pedir.

La licencia queda atada al equipo: la de un computador no sirve en otro.

## Verificar la descarga (SHA-256)

```
c4d64f5a677231353a197b9abd78f23bc65099613dfd0a9f99faf1bbaef27b7f  DalmatianCount.MYR.Setup.0.1.0.exe
8454c5e301e9be7612654f74e182f196becfb4595403ec021c802add962f6476  MR_SMARTPARKING_Setup_0.5.0.exe
```

En Windows (PowerShell): `Get-FileHash .\archivo.exe -Algorithm SHA256`.

Windows puede mostrar el aviso de SmartScreen porque los instaladores aún no tienen firma de código: elige "Más información" → "Ejecutar de todas formas".
