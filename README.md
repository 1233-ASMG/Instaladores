# Instaladores URVICOD

Descargas oficiales de los programas de escritorio de URVICOD para Windows.
Este repositorio solo guarda los instaladores; el código de cada programa vive en su propio repositorio privado.

| Programa | Última versión | Descarga directa |
|---|---|---|
| DalmatianCount MYR (contabilidad) | 0.1.1 | [DalmatianCount.MYR.Setup.0.1.1.exe](https://github.com/1233-ASMG/Instaladores/releases/download/dalmatiancount-v0.1.1/DalmatianCount.MYR.Setup.0.1.1.exe) |
| MR SmartParking (parqueaderos) | 0.5.1 | [MR_SMARTPARKING_Setup_0.5.1.exe](https://github.com/1233-ASMG/Instaladores/releases/download/smartparking-v0.5.1/MR_SMARTPARKING_Setup_0.5.1.exe) |

Todas las versiones están en la pestaña **Releases**. Cada release se llama `<programa>-v<versión>`.

## Activar el programa

1. Instala y abre el programa. La primera vez muestra el **ID de este equipo**.
2. Envía ese ID a URVICOD. Con él se genera tu licencia en el portal de licencias.
3. Pega el código de la licencia en el programa (en DalmatianCount también puedes cargar el archivo `.lic`).
4. Listo: la licencia es perpetua para ese equipo y no se vuelve a pedir.

La licencia queda atada al equipo: la de un computador no sirve en otro.

## Verificar la descarga (SHA-256)

```
c7b55be9318c983e403ac1be92ff5355224ba6c161c9be07639eb99fc535c90e  DalmatianCount.MYR.Setup.0.1.1.exe
3b1a34b6391d6b08809de64507bf66e1d56babd0d703b55c39b1e534b6838a50  MR_SMARTPARKING_Setup_0.5.1.exe
```

En Windows (PowerShell): `Get-FileHash .\archivo.exe -Algorithm SHA256`.

Windows puede mostrar el aviso de SmartScreen porque los instaladores aún no tienen firma de código: elige "Más información" → "Ejecutar de todas formas".
