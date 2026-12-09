# EduControl para Windows

Descarga oficial de **EduControl**, la aplicación de escritorio para registrar
asistencia, organizar estudiantes y asignaturas, gestionar justificaciones y
generar reportes y constancias.

[![Descargar EduControl para Windows](https://img.shields.io/badge/Descargar-EduControl%20para%20Windows-1cb0f6?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/JorgeMeraz107/educontrol-downloads/releases/latest/download/EduControl-Setup.exe)

El enlace siempre descarga la última versión publicada.

- Windows 10/11 de 64 bits.
- Instalación por usuario, sin permisos de administrador.
- Crea accesos directos en el Escritorio y en el Menú Inicio.
- Los datos se guardan localmente y se conservan al desinstalar.

![Panel principal](assets/panel.png)

## Funciones principales

- Registro de asistencia con estados Presente, Ausente, Tarde y Excusado.
- Estudiantes, secciones, asignaturas, períodos y justificaciones.
- Importación de estudiantes desde CSV o Excel.
- Reportes de asistencia y constancias exportables a PDF, Excel, Word y CSV.
- Logo institucional en reportes, constancias y exportaciones.
- Seguimiento de alertas, estudiantes en riesgo y observaciones.
- Bóveda PIN opcional con cifrado AES-256-GCM y respaldos portables.
- Funcionamiento local, sin cuentas, telemetría ni servicios en la nube.

## Capturas

| Panel principal | Registro de asistencia |
| :---: | :---: |
| ![Panel principal](assets/panel.png) | ![Asistencia](assets/asistencia.png) |

| Estudiantes | Reportes |
| :---: | :---: |
| ![Estudiantes](assets/estudiantes.png) | ![Reportes](assets/reportes.png) |

| Configuración | Panel en modo oscuro |
| :---: | :---: |
| ![Configuración](assets/configuracion.png) | ![Panel oscuro](assets/panel-oscuro.png) |

## Instalación

1. Descarga `EduControl-Setup.exe` desde la sección
   **[Releases](https://github.com/JorgeMeraz107/educontrol-downloads/releases)**.
2. Ejecuta el instalador y sigue las instrucciones.
3. Abre **EduControl** desde el menú Inicio o desde el acceso directo del
   escritorio.

El instalador no está firmado digitalmente, por lo que Windows SmartScreen puede
pedir confirmación la primera vez. Descarga únicamente desde este repositorio
oficial y verifica el hash SHA-256 publicado en la versión correspondiente.

## Verificación del instalador

SHA-256 de `EduControl-Setup.exe` (versión 1.0.1):

```text
11372C78C62D03C1D976E63085BAA2EFB4C2D5064C7C5D6618E74846E094E52A
```

En PowerShell puedes comprobarlo con:

```powershell
Get-FileHash .\EduControl-Setup.exe -Algorithm SHA256
```

El resultado debe coincidir con el hash anterior.

## Privacidad

EduControl funciona completamente en el equipo del usuario. Los datos se
guardan en `%APPDATA%\EduControl\data` y no se envían a servidores externos. La
carpeta se puede abrir desde **Configuración → Acerca de → Abrir carpeta de
datos**.

## Soporte

Para soporte, permisos de uso o reportes de errores, contacta al titular del
proyecto.

## Licencia

Software propietario. Todos los derechos reservados. Consulta [LICENSE](LICENSE)
y los avisos de componentes de terceros en
[THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).

Desarrollado por **JMDev — Jorge Meraz** © 2026.
