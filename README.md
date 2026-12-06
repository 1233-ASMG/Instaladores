# Instaladores URVICOD

Descargas oficiales de los programas de escritorio de URVICOD para Windows.
Este repositorio solo guarda los instaladores; el código de cada programa vive en su propio repositorio privado.

| Programa | Última versión | Descarga directa |
|---|---|---|
| DalmatianCount MYR (contabilidad) | 0.1.0 | [DalmatianCount.MYR.Setup.0.1.0.exe](https://github.com/1233-ASMG/Instaladores/releases/download/dalmatiancount-v0.1.0/DalmatianCount.MYR.Setup.0.1.0.exe) |
| MR SmartParking (parqueaderos) | 0.5.0 | [MR_SMARTPARKING_Setup_0.5.0.exe](https://github.com/1233-ASMG/Instaladores/releases/download/smartparking-v0.5.0/MR_SMARTPARKING_Setup_0.5.0.exe) |

Todas las versiones están en la pestaña **Releases**. Cada release se llama `<programa>-v<versión>`.

## Activar el programa

Desde DalmatianCount MYR 0.2.0 y MR SmartParking 0.6.0:

1. Instala y abre el programa.
2. Escribe la **clave de producto** que te entregó URVICOD
   (`DALM-XXXX-XXXX-XXXX` para DalmatianCount, `SMPK-XXXX-XXXX-XXXX` para SmartParking).
3. Pulsa **Activar**: el programa se activa por internet una sola vez y después funciona sin conexión.

¿Sin internet en ese computador? Abre "¿Sin internet? Activación manual", envía el **ID de este
equipo** a URVICOD y pega el código de activación que te devuelvan.

La licencia es perpetua y queda atada al equipo: la de un computador no sirve en otro, y copiar la
carpeta de datos tampoco la lleva.

### Cambiar de computador

En el programa, entra como administrador y pulsa **Liberar esta licencia**
(DalmatianCount: Control → Licencia · SmartParking: Configuración → Licencia y seguridad).
Luego activa el otro equipo con la misma clave. Se permiten 2 cambios al año; si el computador
se dañó y no puedes liberarla, pide a URVICOD que autorice el traslado.

Las versiones anteriores (DalmatianCount 0.1.x, SmartParking 0.5.x) se activan solo con el ID del
equipo y el código que envía URVICOD.

## Verificar la descarga (SHA-256)

```
c4d64f5a677231353a197b9abd78f23bc65099613dfd0a9f99faf1bbaef27b7f  DalmatianCount.MYR.Setup.0.1.0.exe
8454c5e301e9be7612654f74e182f196becfb4595403ec021c802add962f6476  MR_SMARTPARKING_Setup_0.5.0.exe
```

En Windows (PowerShell): `Get-FileHash .\archivo.exe -Algorithm SHA256`.

Windows puede mostrar el aviso de SmartScreen porque los instaladores aún no tienen firma de código: elige "Más información" → "Ejecutar de todas formas".
