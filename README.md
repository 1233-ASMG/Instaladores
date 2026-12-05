# Instaladores URVICOD

Descargas oficiales de los programas de escritorio de URVICOD para Windows.
Este repositorio solo guarda los instaladores; el código de cada programa vive en su propio repositorio privado.

| Programa | Última versión | Descarga directa |
|---|---|---|
| DalmatianCount MYR (contabilidad) | 0.1.2 | [DalmatianCount.MYR.Setup.0.1.2.exe](https://github.com/1233-ASMG/Instaladores/releases/download/dalmatiancount-v0.1.2/DalmatianCount.MYR.Setup.0.1.2.exe) |
| MR SmartParking (parqueaderos) | 0.5.2 | [MR_SMARTPARKING_Setup_0.5.2.exe](https://github.com/1233-ASMG/Instaladores/releases/download/smartparking-v0.5.2/MR_SMARTPARKING_Setup_0.5.2.exe) |

Todas las versiones están en la pestaña **Releases**. Cada release se llama `<programa>-v<versión>`.

## Activar el programa

1. Instala y abre el programa. La primera vez muestra el **ID de este equipo**.
2. Envía ese ID a URVICOD. Con él se genera tu licencia en el portal de licencias.
3. Pega el código de la licencia en el programa (en DalmatianCount también puedes cargar el archivo `.lic`).
4. Listo: la licencia es perpetua para ese equipo y no se vuelve a pedir.

La licencia queda atada al equipo: la de un computador no sirve en otro.

## Verificar la descarga (SHA-256)

```
21f5d8f410d2eb0d88e85f8e7bd50aa2c5bcb15dfd927ffc38cac5c75bda458b  DalmatianCount.MYR.Setup.0.1.2.exe
3ff76e2a1636333eb8118b2544582c040e5061f6964f93be8167261363d6ac5e  MR_SMARTPARKING_Setup_0.5.2.exe
```

En Windows (PowerShell): `Get-FileHash .\archivo.exe -Algorithm SHA256`.

Windows puede mostrar el aviso de SmartScreen porque los instaladores aún no tienen firma de código: elige "Más información" → "Ejecutar de todas formas".
