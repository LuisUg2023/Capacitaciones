# 01. Diagnóstico inicial del Wi-Fi y acceso a Internet

## Objetivo

Determinar si el problema está en la conexión Wi-Fi del teléfono, en el router, en la resolución DNS o en el acceso a Internet. Antes de configurar reverse tethering, conviene establecer una línea base.

## 1. Diferenciar conexión Wi-Fi de acceso a Internet

En Android, revisar:

1. Activar Wi-Fi.
2. Seleccionar la red correcta e introducir la contraseña.
3. Confirmar si Android indica **Conectado**.
4. Abrir un sitio web desde el navegador.
5. Si aparece conectado sin Internet, probar otro dispositivo en la misma red.
6. Reiniciar Wi-Fi en el teléfono y, si corresponde, reiniciar el router.

Una conexión Wi-Fi puede estar establecida aunque no exista salida a Internet. También puede haber acceso por dirección IP y fallar la resolución DNS.

## 2. Pruebas básicas

- Probar la misma red Wi-Fi con otro equipo.
- Probar el teléfono en otra red Wi-Fi conocida.
- Desactivar temporalmente aplicaciones VPN en Android, si existen.
- Revisar **DNS privado** en Android. Para una prueba controlada, utilizar Automático y restaurar después la configuración preferida.
- Comprobar fecha y hora automáticas.

No olvidar volver a activar las protecciones o configuraciones que se hayan cambiado durante el diagnóstico.

## 3. Decisión inicial

| Resultado | Interpretación probable |
|---|---|
| Ningún dispositivo navega | Revisar router o proveedor de Internet |
| Otros dispositivos navegan, el teléfono no | Revisar configuración del teléfono |
| El teléfono se conecta a otra Wi-Fi | Problema específico de la red original |
| Abren sitios por IP, pero no por nombre | Posible problema DNS |
| Wi-Fi funciona, pero se necesita usar Internet del PC por USB | Evaluar reverse tethering |

## 4. Por qué se evaluó reverse tethering

El objetivo posterior fue que el Redmi A5 utilizara la conexión a Internet disponible en Windows a través del cable USB. Esto es distinto de compartir Internet del teléfono hacia el PC (*USB tethering*).

- **USB tethering tradicional:** Android comparte sus datos/conexión con el PC.
- **Reverse tethering:** el PC comparte su conexión con Android. Gnirehtet implementa esta segunda modalidad mediante ADB.

## Registro de diagnóstico

Anotar fecha, red probada, estado Wi-Fi, mensaje de Android y si otros dispositivos navegan. No asumir que el problema está resuelto solo porque el teléfono muestra el icono Wi-Fi.
