# Yuboard

Pizarra de diagramas de red para Windows y Mac. Funciona sin conexión y guarda los diagramas en tu equipo.

Fork creado por Nicolás. Idea original: Jose P.

Este repositorio contiene solo las descargas.

## Usar en Windows

Yuboard es portable: no se instala ni pide permisos de administrador.

1. Abre [Releases](../../releases/latest) y descarga `Yuboard.exe`. El archivo `latest.json` lo usa la aplicación para actualizarse: no necesitas descargarlo.
2. Déjalo en una carpeta propia donde puedas escribir, por ejemplo dentro de Documentos.
3. Ábrelo.

## Usar en Mac

Requiere un Mac con Apple Silicon (M1 o posterior) y macOS 13 o superior.

1. Abre [Releases](../../releases/latest) y descarga `Yuboard-mac.dmg`.
2. Ábrelo y arrastra Yuboard a Aplicaciones.
3. Abre Yuboard desde Aplicaciones.

Yuboard no está verificado por Apple, por lo que macOS lo bloquea la primera vez. Antes de autorizarlo, confirma que lo descargaste desde este repositorio y verifica su huella en Terminal:

```bash
shasum -a 256 ~/Downloads/Yuboard-mac.dmg
```

| Versión | SHA-256 de `Yuboard-mac.dmg` |
| --- | --- |
| 1.0.1 | `e3ea1be11cd142215d3a47f46cb832d30e5944d8efd734aca7ddc79b25149dcb` |

Si coincide, intenta abrir Yuboard una vez. Luego entra a **Configuración del Sistema**, **Privacidad y seguridad**, busca el aviso sobre Yuboard en la sección Seguridad y elige **Abrir de todos modos**. macOS lo pide una sola vez. El procedimiento está en el [soporte de Apple](https://support.apple.com/es-lamr/guide/mac-help/mh40617/mac).

Si no coincide, no lo abras y bórralo. En un equipo administrado por tu empresa, consulta primero con el área de TI.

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

Yuboard avisará cuando haya una versión nueva y permitirá actualizar desde la aplicación. También puedes descargar el archivo más reciente y reemplazar el anterior con Yuboard cerrado.

## Quitar

En Windows, cierra Yuboard y borra su carpeta. En Mac, ciérralo y mueve Yuboard de Aplicaciones a la Papelera. Tus diagramas no se borran si los guardaste en otro lugar.
