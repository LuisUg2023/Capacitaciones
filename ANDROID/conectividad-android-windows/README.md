# Conectividad Android–Windows: diagnóstico, emulación y control por USB

Manual práctico para diagnosticar problemas de conexión Wi-Fi en Android, preparar un entorno de emulación con Android Studio y controlar un teléfono Android desde Windows mediante ADB y scrcpy. Incluye una práctica de *reverse tethering* para compartir con el teléfono la conexión a Internet del PC usando Gnirehtet.

> **Estado de la práctica:** ADB reconoce y autoriza el Redmi A5; scrcpy está instalado; Gnirehtet instala su cliente y establece conexión con el dispositivo. Sin embargo, durante las pruebas documentadas el teléfono todavía no consigue navegar. Este manual registra el diagnóstico sin presentar ese problema como resuelto.

## 1. Objetivos

- Diferenciar un problema de Wi-Fi del teléfono de un problema de acceso a Internet.
- Preparar Android Studio y un dispositivo virtual Android (AVD).
- Habilitar la depuración USB y comprobar la comunicación con ADB.
- Visualizar y controlar un Android físico desde Windows con scrcpy.
- Configurar Gnirehtet para transportar el tráfico del teléfono por la conexión del PC.
- Diagnosticar fallos de túnel, DNS, VPN, firewall y conectividad TCP.

## 2. Escenario y arquitectura

Se trabajó con Windows 11, un Xiaomi Redmi A5 y conexión USB. El PC dispone de acceso a Internet y el teléfono se conecta por USB para depuración y transporte de tráfico.

```text
                 Internet
                    |
             Wi-Fi / Ethernet
                    |
              +-----------+
              | Windows 11|
              |           |
              | ADB       |<------> Android Debug Bridge
              | scrcpy    |<------> Control y pantalla
              | Gnirehtet |<------> Relay / túnel TCP
              +-----------+
                    |
                 USB
                    |
             +-------------+
             | Redmi A5    |
             | Android     |
             | Cliente VPN |
             +-------------+
```

**No confundir:**
- **Emulador Android (AVD):** dispositivo virtual que se ejecuta dentro del PC. No necesita un teléfono conectado por USB.
- **scrcpy:** muestra y permite controlar un teléfono físico mediante ADB. No proporciona Internet.
- **Gnirehtet:** permite que el teléfono utilice la conexión de red del PC mediante un túnel ADB/VPN local. No es un emulador ni sustituye a scrcpy.

## 3. Entorno utilizado

| Componente | Entorno / versión observada |
|---|---|
| Sistema anfitrión | Windows 11 |
| Teléfono físico | Xiaomi Redmi A5 |
| Android SDK Platform Tools | ADB 1.0.41 |
| Versión de ADB reportada | 37.0.1-15733141 |
| scrcpy | Paquete instalado mediante WinGet; carpeta scrcpy-win64-v5.0.1 |
| Gnirehtet | Rust v2.5.1 para Windows |
| Android Studio | Instalado |

La ruta de ADB observada en este equipo fue:

```text
C:\Users\ASUS\AppData\Local\Microsoft\WinGet\Packages\Genymobile.scrcpy_Microsoft.Winget.Source_8wekyb3d8bbwe\scrcpy-win64-v5.0.1\adb.exe
```

Las rutas pueden cambiar en otros equipos. Para comprobar la instalación:

```powershell
adb version
where.exe adb
scrcpy --version
```

## 4. Índice del manual

1. [Diagnóstico inicial del Wi-Fi y acceso a Internet](01-diagnostico-wifi/README.md)
2. [Android Studio y emulador virtual](02-android-studio-emulador/README.md)
3. [ADB y depuración USB](03-adb-depuracion-usb/README.md)
4. [Control del teléfono con scrcpy](04-scrcpy-control-android/README.md)
5. [Compartir Internet mediante Gnirehtet](05-gnirehtet-reverse-tethering/README.md)
6. [Diagnóstico y solución de problemas](06-diagnostico-y-solucion/README.md)

## 5. Resultado registrado

- [x] Android Studio instalado.
- [x] scrcpy instalado en Windows.
- [x] Depuración USB autorizada en el Redmi A5.
- [x] ADB detecta el dispositivo en estado `device`.
- [x] Gnirehtet instala correctamente su aplicación cliente.
- [x] El relay informa `Client #0 connected`.
- [ ] Navegación desde el Redmi A5 a través de Gnirehtet.
- [ ] Confirmación final de resolución DNS y tráfico TCP desde Android.

### Salida de ADB observada

```text
863d0058304830363451109b72956c  device
```

### Salida de Gnirehtet observada

```text
Relay server started
Installing gnirehtet client...
Success
Starting client...
Client #0 connected
```

También se observaron eventos TCP/UDP y errores de lectura TCP con `TimedOut` (error de Windows 10060). La conexión del cliente al relay confirma que se estableció parte del mecanismo, pero no demuestra que el teléfono tenga navegación funcional.

## 6. Criterios para considerar la práctica terminada

La práctica se considera satisfactoria cuando:
1. ADB identifica el dispositivo como `device`.
2. Gnirehtet mantiene el cliente conectado.
3. Android muestra la VPN de Gnirehtet activa, sin otra VPN interfiriendo.
4. El teléfono resuelve nombres DNS y accede a sitios HTTPS.
5. Se puede detener Gnirehtet y comprobar que el teléfono vuelve a su conexión normal.

## 7. Referencias oficiales

- [Android Studio](https://developer.android.com/studio)
- [Android Emulator](https://developer.android.com/studio/run/emulator)
- [Android Debug Bridge (ADB)](https://developer.android.com/tools/adb)
- [scrcpy – Genymobile](https://github.com/Genymobile/scrcpy)
- [Gnirehtet – Genymobile](https://github.com/Genymobile/gnirehtet)

## 8. Aviso

Los comandos se ejecutan en un equipo propio y con un dispositivo autorizado. No se deben desactivar permanentemente el firewall ni los controles de seguridad para solucionar un problema de conectividad. Antes de cambiar reglas de red, se deben recopilar resultados de diagnóstico.
