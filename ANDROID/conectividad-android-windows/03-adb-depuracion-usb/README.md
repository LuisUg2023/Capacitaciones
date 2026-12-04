# 03. ADB y depuración USB

## Objetivo

Configurar Android Debug Bridge (ADB) para que Windows pueda comunicarse con el teléfono Android mediante USB.

## 1. Instalar Platform-Tools

Descargar Android SDK Platform-Tools desde:

https://developer.android.com/tools/releases/platform-tools

Extraer el paquete y agregar su carpeta al PATH de Windows, o ejecutar PowerShell desde esa carpeta.

Comprobar:

```powershell
adb version
where.exe adb
```

En el entorno de esta práctica se observó ADB 1.0.41, versión 37.0.1-15733141.

## 2. Habilitar opciones de desarrollador

En el teléfono Android:

1. Abrir **Ajustes**.
2. Entrar en **Acerca del teléfono**.
3. Localizar el número de compilación o la opción equivalente del fabricante.
4. Pulsar repetidamente hasta habilitar las opciones de desarrollador (la ruta puede variar por versión).
5. Volver a Ajustes y abrir **Opciones de desarrollador**.
6. Activar **Depuración USB**.

Conectar el teléfono al PC mediante un cable USB que permita transferencia de datos.

## 3. Autorizar el PC

Ejecutar:

```powershell
adb devices
```

En el teléfono aparecerá una solicitud para permitir la depuración USB. Verificar la huella RSA y autorizar únicamente el equipo propio o de confianza.

Estados habituales:

| Estado | Significado | Acción |
|---|---|---|
| `device` | Dispositivo autorizado | Continuar |
| `unauthorized` | Falta autorización en Android | Desbloquear el teléfono y aceptar el diálogo |
| `offline` | ADB no logra comunicarse normalmente | Reconectar USB y reiniciar el servidor ADB |
| No aparece | Problema de cable, puerto, driver o modo USB | Revisar conexión y controladores |

## 4. Reiniciar el servidor ADB

Si el dispositivo no aparece o queda en un estado incorrecto:

```powershell
adb kill-server
adb start-server
adb devices
```

También se puede desconectar y reconectar el cable USB. Evitar revocar autorizaciones salvo que exista una razón para volver a emparejar el equipo.

## 5. Resultado observado en el Redmi A5

El dispositivo quedó autorizado y ADB mostró:

```text
863d0058304830363451109b72956c  device
```

Este resultado confirma que ADB reconoce el teléfono; no confirma acceso a Internet.

## 6. Seleccionar un dispositivo concreto

Si hay varios dispositivos conectados:

```powershell
adb devices
adb -s SERIAL_DEL_DISPOSITIVO shell
```

Sustituir `SERIAL_DEL_DISPOSITIVO` por el identificador real mostrado por ADB.

## Referencias

- https://developer.android.com/tools/adb
- https://developer.android.com/tools/adb#Enabling
