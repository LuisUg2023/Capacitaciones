# 04. Control del teléfono Android con scrcpy

## Objetivo

Visualizar e interactuar con la pantalla del teléfono físico desde Windows mediante USB.

## 1. Instalar scrcpy

Proyecto oficial:

https://github.com/Genymobile/scrcpy

Se puede instalar mediante WinGet en Windows:

```powershell
winget install Genymobile.scrcpy
```

Si ya está instalado, comprobar:

```powershell
scrcpy --version
adb version
```

La versión observada durante esta práctica correspondía al paquete scrcpy-win64-v5.0.1.

## 2. Preparar el teléfono

- Activar depuración USB.
- Conectar un cable USB de datos.
- Desbloquear la pantalla.
- Aceptar la autorización RSA de ADB.
- Confirmar que `adb devices` muestra el teléfono como `device`.

## 3. Iniciar scrcpy

```powershell
scrcpy
```

Se abrirá una ventana con la pantalla del teléfono. Se puede interactuar mediante ratón y teclado según las funciones compatibles con el dispositivo y la versión de scrcpy.

Si hay varios dispositivos conectados:

```powershell
scrcpy --serial SERIAL_DEL_DISPOSITIVO
```

## 4. Diagnóstico

| Síntoma | Revisión |
|---|---|
| No se abre scrcpy | Comprobar instalación y PATH |
| No aparece el teléfono | Ejecutar `adb devices` |
| Estado unauthorized | Aceptar el diálogo RSA en Android |
| Pantalla negra o bloqueada | Desbloquear el teléfono y revisar restricciones del fabricante |
| Varios dispositivos | Especificar el serial |

## 5. Relación con Gnirehtet

scrcpy y Gnirehtet pueden utilizar ADB, pero cumplen funciones diferentes:
- scrcpy transmite pantalla y controles.
- Gnirehtet crea un mecanismo de transporte de tráfico de red desde Android hacia el PC.

Tener scrcpy funcionando no significa que el teléfono esté navegando por la conexión del PC.

## Referencia

https://github.com/Genymobile/scrcpy
