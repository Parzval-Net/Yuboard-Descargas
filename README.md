# Yuboard

Pizarra de diagramas de red para Windows. Funciona sin conexión y guarda los diagramas en tu equipo.

Fork creado por Nicolás. Idea original: Jose P.

Este repositorio contiene solo las descargas.

## Usar

Yuboard es portable: no se instala ni pide permisos de administrador.

1. Abre [Releases](../../releases/latest) y descarga `Yuboard.exe`. El archivo `latest.json` lo usa la aplicación para actualizarse: no necesitas descargarlo.
2. Déjalo en una carpeta propia donde puedas escribir, por ejemplo dentro de Documentos.
3. Ábrelo.

## Advertencias de Windows

Yuboard no tiene firma digital de Windows, por lo que el sistema no puede comprobar quién lo publica. Al abrirlo puede aparecer uno de estos cuadros:

- **Advertencia de seguridad de Abrir archivo**, con el texto "No se pudo comprobar el editor". Tiene los botones **Ejecutar** y **Cancelar**.
- **SmartScreen**. Para continuar se elige **Más información** y luego **Ejecutar de todas formas**.

Antes de continuar, confirma que descargaste el archivo desde este repositorio y verifica su huella. Abre PowerShell en la carpeta donde lo dejaste y ejecuta:

```powershell
Get-FileHash .\Yuboard.exe -Algorithm SHA256
```

El resultado debe ser igual al de tu versión, sin importar mayúsculas o minúsculas:

| Versión | SHA-256 de `Yuboard.exe` |
| --- | --- |
| 1.0.1 | `6701c6bc20e99dadad626e1f8790d4e0b58193a61f1e97aed638897b54445928` |
| 1.0.0 | `94c34ca53d6c4a00a822541cde0403df34b6021cdd7fd342c49694162e38d455` |

Si no coincide, no lo ejecutes y bórralo. En un equipo administrado por tu empresa, consulta primero con el área de TI.

## Actualizar

Yuboard avisará cuando haya una versión nueva y permitirá actualizar desde la aplicación. También puedes descargar el `Yuboard.exe` más reciente y reemplazar el anterior con Yuboard cerrado.

## Quitar

Cierra Yuboard y borra su carpeta. Tus diagramas no se borran si los guardaste en otro lugar.
