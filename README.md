# Pal AutoPing 2.0.43

**Network Monitoring · IT/OT · Diagnostics · AI Network Assist**

![Version](https://img.shields.io/badge/version-2.0.43-7057c8) ![Platform](https://img.shields.io/badge/Windows-x86%20%7C%20x64-0078D4) ![.NET](https://img.shields.io/badge/.NET-10-512BD4) ![License](https://img.shields.io/badge/license-GPL--3.0--only-green) ![Languages](https://img.shields.io/badge/languages-5-168b91)

**[🌐 Web oficial / Official website](https://palentino.es/palautoping)** · **[Español](#español)** · **[English](#english)**

---

## Español

**Pal AutoPing** es una aplicación de código abierto para monitorizar, diagnosticar y documentar infraestructuras de red en Windows. Desarrollada en C#, WPF y .NET 10, combina el sondeador de IP clásico con herramientas visuales de administración multisede, alertas, inventario IT/OT e inteligencia artificial opcional.

La serie 2.x es una reimplementación independiente de Pal AutoPing 1.x. Está orientada tanto a administradores de sistemas y redes como a profesionales de mantenimiento industrial, pequeñas empresas y laboratorios de aprendizaje.

### Características principales

| Módulo | Funcionalidad |
| --- | --- |
| Monitorización ICMP | Sondeo concurrente, temporizador visible, reintentos, intervalos individuales y planificador independiente opcional. |
| Network Map PRO | Mapas multisede, arrastrar y soltar, conexiones documentadas, minimapa, zoom, organización automática y modo NOC. |
| Descubrimiento LAN | Detección IPv4, ARP, DNS inverso e identificación de asignatarios OUI mediante catálogo opcional. |
| Servicios y dependencias | Comprobaciones TCP, HTTP y DNS, ventanas de mantenimiento, dependencias y detección de intermitencias. |
| SNMP Intelligence PRO | Lectura SNMP v2c y v3 authPriv (SHA-256/AES-128), IF-MIB, uptime, estado de interfaces, tráfico Rx/Tx y alarmas de puertos críticos durante la sesión. |
| Notification Center PRO | SMTP, Telegram, webhook, Discord, avisos de Windows y sonidos; colas persistentes y reglas por evento. |
| Datos | JSON o SQLite local y replicación SQL de resultados a MySQL/MariaDB; perfiles independientes y copias de recuperación. |
| Report Studio & SLA | Informes por equipo y sede, latencia, cobertura temporal y disponibilidad ICMP estimada; exportaciones CSV y HTML. |
| Historical Analytics | Archivo SQLite auxiliar opcional, retención de 7 a 90 días e informes HTML diarios o semanales mientras el escritorio está activo. |
| Security & Diagnostics | Auditoría de configuración, diagnóstico de persistencia e inspector manual de certificados TLS. |
| Device Inventory PRO | Fabricante, modelo, número de serie, firmware, ubicación, responsable, etiquetas, criticidad, IT/OT y garantías. |
| Windows Service PRO | Servicio opcional con sondeo ICMP desatendido y avisos SMTP/Telegram configurables. |
| AI Network Assist | OpenRouter, OpenAI, Claude, Gemini, Ollama y LM Studio; asistencia de diagnóstico sin ejecución automática de comandos. |

### Interfaz e idiomas

- **Aurora Dark** y **Studio Light**, con mapas interactivos, gráficas de latencia y Centro de opciones.
- Español, English, Français, Deutsch y 简体中文 (chino simplificado).
- Detección automática del idioma de presentación de Windows o selección manual en **Opciones → General → Idioma de la aplicación**. Los idiomas no admitidos utilizan inglés.
- Los cambios de idioma y tema se aplican al reiniciar completamente la aplicación. Algunos mensajes técnicos, informes y módulos secundarios aún no están totalmente traducidos.

### Novedades de la versión 2.0.43 — Fluent Theme Polish

Plantillas propias para desplegables no editables, elementos de selección, menús y menús contextuales; colores de popup adaptados a ambos temas; barra de acciones agrupada con iconografía vectorial y Centro de opciones renovado. Se mantienen los motores de monitorización, las cinco lenguas, las dependencias y los formatos de almacenamiento existentes.

### Descarga e instalación

Consulta **Releases** en este repositorio o la [web oficial](https://palentino.es/palautoping). Las distribuciones previstas son:

| Archivo | Edición |
| --- | --- |
| `PalAutoPing-2.0.43-setup-x86.exe` | Instalador Windows de 32 bits |
| `PalAutoPing-2.0.43-setup-x64.exe` | Instalador Windows de 64 bits |
| `PalAutoPing-2.0.43-portable-x86.zip` | Portable de 32 bits |
| `PalAutoPing-2.0.43-portable-x64.zip` | Portable de 64 bits |
| `SHA256SUMS.txt` | Hashes SHA-256 de los paquetes generados |

Utiliza una versión de Windows compatible con .NET 10 y la arquitectura seleccionada. Los paquetes generados por el proyecto son autocontenidos; no requieren instalar previamente el runtime de .NET en un sistema compatible. Para usar la edición portable, extrae **todo** el ZIP a una carpeta escribible y ejecuta `PalAutoPing.exe`. Inno Setup solo es necesario para construir instaladores, no para utilizar la aplicación.

Comprueba el hash del archivo descargado con PowerShell y compáralo con el publicado:

```powershell
Get-FileHash .\PalAutoPing-2.0.43-portable-x64.zip -Algorithm SHA256
```

### Primeros pasos

1. Crea una sede y añade dispositivos desde la biblioteca de objetos, indicando su nombre y dirección IP o DNS.
2. Organiza el mapa y documenta las conexiones entre equipos. También puedes importar un CSV como [`ejemplo.csv`](ejemplo.csv).
3. Configura los intervalos, reintentos y alertas en el Centro de opciones. Inicia el sondeo si no está activo.
4. Consulta el monitor clásico, el dashboard, el historial y los informes. Activa el histórico avanzado si necesitas retención prolongada.
5. Configura SNMP, MySQL, IA o el servicio de Windows únicamente si los necesitas.

### Datos, seguridad y alcance

El perfil instalado utiliza `%LOCALAPPDATA%\Palentino\PalAutoPing`; el portable utiliza una carpeta `Data` junto al ejecutable cuando existe `portable.flag`. Puedes abrir un perfil independiente con `PalAutoPing.exe --profile nombre`. Haz copias de la carpeta de perfil con la aplicación cerrada; el histórico auxiliar no forma parte de una copia JSON. No se garantiza migración automática desde 1.x.

Las credenciales compatibles se protegen mediante DPAPI; protege también los archivos del perfil y utiliza cuentas dedicadas. SNMP v2c no cifra las comunicaciones: se recomienda SNMPv3 y acceso de solo lectura en redes de gestión. Realiza descubrimientos únicamente en redes propias o autorizadas.

La IA es voluntaria, permite revisar el contexto antes de cada consulta remota y no ejecuta comandos. Los proveedores externos pueden generar costes. Revisa cualquier información que introduzcas antes de enviarla.

El servicio de Windows se activa desde **Opciones → General → Servicio de Windows** en la edición instalada, requiere autorización administrativa y utiliza datos separados del escritorio. Admite ICMP y avisos SMTP/Telegram; no ejecuta todos los módulos de escritorio. Consulta [SERVICIO_WINDOWS.md](SERVICIO_WINDOWS.md) antes de activarlo o actualizar la instalación.

Una falta de respuesta ICMP no demuestra por sí sola que un servicio esté caído. Los informes distinguen disponibilidad estimada y cobertura de observación; no certifican un SLA contractual. Las líneas del mapa representan conexiones documentadas, no una topología física descubierta automáticamente.

---

## English

**Pal AutoPing** is an open-source Windows application for monitoring, diagnosing and documenting network infrastructure. Built with C#, WPF and .NET 10, it combines classic IP polling with visual multi-site administration, alerts, IT/OT inventory and optional AI assistance.

The 2.x series is an independent reimplementation of Pal AutoPing 1.x, designed for network and system administrators, industrial maintenance professionals, small businesses and learning labs.

### Key features

| Module | Functionality |
| --- | --- |
| ICMP monitoring | Concurrent polling, visible countdown timer, retries, per-device intervals and optional independent scheduler. |
| Network Map PRO | Interactive multi-site maps, drag-and-drop, documented connections, minimap, zoom, automatic layout and NOC mode. |
| LAN discovery | IPv4 discovery, ARP, reverse DNS and OUI assignee lookup using an optional catalog. |
| Services and dependencies | TCP, HTTP and DNS checks, maintenance windows, dependencies and flapping detection. |
| SNMP Intelligence PRO | Read-only SNMP v2c and v3 authPriv (SHA-256/AES-128), IF-MIB, uptime, interface status, Rx/Tx traffic and session-based critical port alarms. |
| Notification Center PRO | SMTP, Telegram, webhooks, Discord, Windows notifications and sounds; persistent queues and event rules. |
| Storage | Local JSON or SQLite, SQL result replication to MySQL/MariaDB, independent profiles and recovery backups. |
| Report Studio & SLA | Device and site reports, latency, observation coverage, estimated ICMP availability, CSV and HTML exports. |
| Historical Analytics | Optional separate SQLite archive, 7–90-day retention and daily or weekly HTML reports while the desktop application is running. |
| Security & Diagnostics | Configuration audit, persistence diagnostics and manual TLS certificate inspector. |
| Device Inventory PRO | Vendor, model, serial number, firmware, location, owner, tags, criticality, IT/OT classification and warranty. |
| Windows Service PRO | Optional unattended ICMP monitoring with configurable SMTP and Telegram alerts. |
| AI Network Assist | OpenRouter, OpenAI, Claude, Gemini, Ollama and LM Studio; diagnostic assistance without automatic command execution. |

### Interface and languages

- **Aurora Dark** and **Studio Light**, interactive maps, latency charts and an Options Center.
- Spanish, English, French, German and Simplified Chinese.
- Automatic Windows display-language detection or manual selection under **Options → General → Application language**. Unsupported languages fall back to English.
- Language and theme changes require a full application restart. Some technical messages, reports and secondary modules are not fully localized yet.

### What's new in 2.0.43 — Fluent Theme Polish

Custom templates for non-editable dropdowns, selection items, menus and context menus; popup colors adapted to both themes; a grouped action toolbar with vector icons and a refreshed Options Center. Existing monitoring engines, five languages, dependencies and storage formats are preserved.

### Download and installation

Visit this repository's **Releases** section or the [official website](https://palentino.es/palautoping). The intended distributions are listed in the Spanish download table above: x86/x64 installers, x86/x64 portable ZIP archives and SHA-256 checksums.

Use a Windows version supported by .NET 10 and the selected architecture. Packages built by the project are self-contained and do not require a separate .NET runtime installation on supported systems. For portable use, extract the **entire** ZIP archive into a writable directory and run `PalAutoPing.exe`. Inno Setup is only needed to build installer EXEs, not to run the application.

Verify the downloaded package's SHA-256 hash using `Get-FileHash` and compare it with the published checksum.

### Getting started

1. Create a site and add devices from the object library, entering their name and IP address or DNS hostname.
2. Arrange the map and document connections. CSV import is also available; see [`ejemplo.csv`](ejemplo.csv).
3. Configure intervals, retries and alerts in the Options Center. Start polling if it is not already active.
4. Review the classic monitor, dashboard, history and reports. Enable Historical Analytics for extended retention.
5. Configure SNMP, MySQL, AI or the Windows Service only when needed.

### Data, security and scope

Installed profiles are stored under `%LOCALAPPDATA%\Palentino\PalAutoPing`; portable profiles use a `Data` directory next to the executable when `portable.flag` is present. Use `PalAutoPing.exe --profile name` for an independent profile. Back up the entire profile directory with the application closed; the separate telemetry archive is not included in JSON backups. Automatic migration from 1.x is not guaranteed.

Supported credentials are protected using DPAPI. Secure profile files and use dedicated accounts. SNMP v2c is unencrypted; prefer read-only SNMPv3 on trusted management networks. Only scan networks you own or are authorized to administer.

AI assistance is optional and requires review and confirmation before remote requests. It does not execute commands. External providers may charge usage fees. Review manually entered information before sending it.

The Windows Service is optional, requires administrative authorization and uses a separate data store. It supports unattended ICMP polling and SMTP/Telegram alerts, not every desktop module. See [SERVICIO_WINDOWS.md](SERVICIO_WINDOWS.md) before enabling the service or upgrading the installation.

An unanswered ICMP probe does not necessarily mean a service is down. Reports distinguish estimated availability from observation coverage and do not certify contractual SLAs. Map connections are documented relationships, not automatically discovered physical topology.

---

## Compilar / Build from source

**Requisitos / Requirements:** Windows, stable .NET 10 SDK, PowerShell 5.1 or later, NuGet access for package restoration, and optionally Visual Studio with .NET 10 support. Inno Setup with support for the supplied ISS script (6.3+ syntax) is required only for installers.

Desde la raíz del repositorio / From the repository root:

```powershell
foreach ($arch in @('x86','x64')) {
    dotnet build .\src\PalAutoPing\PalAutoPing.csproj -c Release -r "win-$arch"
    if ($LASTEXITCODE -ne 0) { throw "Build failed: $arch" }
}
```

También puedes abrir `PalAutoPing.sln` en Visual Studio. / You can also open `PalAutoPing.sln` in Visual Studio.

### Pruebas / Tests

```powershell
foreach ($arch in @('x86','x64')) {
    dotnet publish .\tests\PalAutoPing.SmokeTests\PalAutoPing.SmokeTests.csproj -c Release -r "win-$arch" --self-contained true -o "test-publish\win-$arch"
    if ($LASTEXITCODE -ne 0) { throw "Test publish failed: $arch" }
    & ".\test-publish\win-$arch\PalAutoPing.SmokeTests.exe" --arch $arch
    if ($LASTEXITCODE -ne 0) { throw "Tests failed: $arch" }
}
```

### Empaquetado / Packaging (sin BAT / no batch files)

```powershell
# Automatic: portable packages and installers if a compiler is found
powershell -NoProfile -ExecutionPolicy Bypass -File .\BUILD_DISTRIBUTION.ps1 -Mode Auto

# Portable packages only, no Inno Setup required
powershell -NoProfile -ExecutionPolicy Bypass -File .\BUILD_DISTRIBUTION.ps1 -Mode Portable

# Require all four packages
powershell -NoProfile -ExecutionPolicy Bypass -File .\BUILD_DISTRIBUTION.ps1 -Mode Required
```

El directorio `dist` contiene los paquetes generados y sus hashes. Los logs se guardan en `logs`. Si Inno Setup no se detecta, ejecuta el diagnóstico o especifica una ruta de confianza. / Generated packages and checksums are stored in `dist`; logs are stored in `logs`. If Inno Setup is not detected, run the diagnostic or specify a trusted compiler path.

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\DIAGNOSTICAR_INNO.ps1
# Example: use the actual path on your machine
$env:ISCC = "$env:LOCALAPPDATA\Programs\Inno Setup 6\ISCC.exe"
```

Consulta / See [COMPILAR_SIN_BAT.md](COMPILAR_SIN_BAT.md). Stop if a command fails; do not distribute incomplete outputs.

## Estructura / Repository layout

```text
src/PalAutoPing/                 Windows application and UI resources
tests/PalAutoPing.SmokeTests/     Automated smoke tests
installer/                      Inno Setup installer definition
PalAutoPing.sln                 Visual Studio solution
schema_mysql.sql                SQL schema
BUILD_DISTRIBUTION.ps1          Distribution build workflow
LICENSE                         GNU GPL v3 license text
```

## Documentación / Documentation

- [Build instructions / Compilación sin BAT](COMPILAR_SIN_BAT.md)
- [Windows Service / Servicio de Windows](SERVICIO_WINDOWS.md)
- [Tests / Pruebas](TESTS.md)
- [Validation checklist / Lista de validación](CHECKLIST_VALIDACION.md)
- [2.0.43 visual audit / Auditoría visual](AUDITORIA_2.0.43.md)
- [2.0.42 stability audit / Auditoría de estabilidad](AUDITORIA_2.0.42.md)
- [Third-party SNMP notices / Avisos de terceros](THIRD_PARTY_SNMP.md)

## Estado del proyecto / Project status

La versión 2.0.43 conserva **157 pruebas C# definidas**. Su revisión estática está documentada; la compilación, ejecución de las pruebas, validación visual y pruebas de integración de esta revisión en Windows quedan pendientes de confirmación. Evalúa el producto en un entorno de pruebas antes de utilizarlo en producción.

Version 2.0.43 retains **157 defined C# tests**. Static review is documented; Windows compilation, test execution, visual validation and integration testing for this revision still require confirmation. Evaluate the software in a test environment before deploying it to production.

## Contribuciones / Contributing

Se agradecen los informes de errores, mejoras y traducciones. Incluye versión, arquitectura, sistema operativo, idioma, tema, pasos de reproducción y registros relevantes. Elimina antes cualquier IP privada, credencial, token o dato confidencial. Puedes usar Issues y Pull Requests del repositorio.

Bug reports, improvements and translations are welcome. Include the version, architecture, OS, language, theme, reproduction steps and relevant logs. Remove private IPs, credentials, tokens and confidential information before sharing. Use repository Issues and Pull Requests.

## Licencia / License

Copyright © 2026 **Óscar de la Cuesta Campillo**.

Pal AutoPing se distribuye bajo la **GNU General Public License, versión 3 (GPL-3.0-only)**. Consulta [LICENSE](LICENSE). Las dependencias de terceros mantienen sus propias licencias. El software se proporciona sin garantía, según los términos de la licencia.

Pal AutoPing is distributed under the **GNU General Public License, version 3 (GPL-3.0-only)**. See [LICENSE](LICENSE). Third-party dependencies retain their respective licenses. The software is provided without warranty under the license terms.

## Autor / Author

**Óscar de la Cuesta Campillo — Palentino**

- Web oficial / Official website: https://palentino.es/palautoping
- Blog: https://palentino.es/

*Software libre, monitorización profesional y tecnología al alcance de todos.*

*Open-source software, professional network monitoring and technology accessible to everyone.*
