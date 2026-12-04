# 02. Android Studio y emulador virtual

## Objetivo

Preparar un dispositivo Android virtual en Windows para probar aplicaciones y familiarizarse con Android sin depender continuamente del teléfono físico.

## 1. Instalar Android Studio

Descargarlo desde el sitio oficial:

https://developer.android.com/studio

Durante la instalación, incluir los componentes recomendados:
- Android Studio.
- Android SDK.
- Android SDK Platform-Tools.
- Android Emulator.
- Android Virtual Device (AVD).

Abrir Android Studio y completar el asistente de configuración del SDK.

## 2. Crear un dispositivo virtual (AVD)

1. Abrir Android Studio.
2. Entrar en **Device Manager**.
3. Seleccionar **Create Device**.
4. Elegir un perfil de teléfono.
5. Seleccionar una imagen del sistema Android compatible.
6. Descargar la imagen si todavía no está instalada.
7. Finalizar la creación del AVD.
8. Pulsar **Run** para iniciar el emulador.

La primera ejecución puede tardar más mientras se inicializa el dispositivo virtual.

## 3. Verificar conectividad del emulador

El emulador normalmente utiliza la conexión de red del equipo anfitrión. Abrir el navegador del AVD y comprobar el acceso a un sitio HTTPS.

Si no hay conexión:
- Confirmar que Windows sí tiene Internet.
- Revisar VPN, proxy y firewall del anfitrión.
- Cerrar y volver a iniciar el emulador.
- Revisar la configuración de red del AVD.

La conectividad del emulador no demuestra que el teléfono físico tenga conectividad ni que Gnirehtet esté funcionando.

## 4. ADB y el emulador

Con el emulador iniciado:

```powershell
adb devices
```

ADB puede mostrar uno o varios dispositivos: el emulador y el teléfono físico, si ambos están conectados.

Ejemplo ilustrativo:

```text
List of devices attached
emulator-5554    device
<serial-del-telefono>    device
```

Los identificadores anteriores son ejemplos; los valores reales dependen del equipo.

## 5. Diferencias entre AVD y teléfono físico

| Característica | Emulador AVD | Teléfono físico |
|---|---|---|
| Hardware | Virtualizado | Real |
| Se ejecuta en | Windows | Android |
| Requiere USB | No | Para ADB USB, sí |
| Prueba Wi-Fi real | No reproduce exactamente el hardware Wi-Fi | Sí |
| scrcpy | No es el caso de uso principal | Sí |
| Gnirehtet | No asumir compatibilidad equivalente | Caso de uso habitual |

## Referencias

- https://developer.android.com/studio
- https://developer.android.com/studio/run/emulator
