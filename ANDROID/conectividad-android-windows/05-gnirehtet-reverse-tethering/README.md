# 05. Reverse tethering con Gnirehtet

## Objetivo

Compartir con un teléfono Android la conexión de Internet de Windows mediante USB y ADB.

Proyecto oficial: https://github.com/Genymobile/gnirehtet

Gnirehtet implementa reverse tethering para Android sin requerir root. La versión Rust v2.5.1 fue utilizada en esta práctica.

## 1. Descargar y extraer

Descargar la versión para Windows desde la sección Releases del proyecto oficial:

https://github.com/Genymobile/gnirehtet/releases

Extraer el archivo ZIP en una carpeta local. En este entorno se utilizó:

```text
C:\Users\ASUS\Downloads\gnirehtet-rust-win64
```

La distribución para Windows incluye el ejecutable y el APK cliente.

## 2. Verificar ADB antes de iniciar

Conectar el teléfono y ejecutar:

```powershell
adb devices
```

Debe aparecer como `device`, no como `unauthorized` ni `offline`.

Si ADB no está disponible en PATH, utilizar la ruta completa del ejecutable o añadir Platform-Tools al PATH.

## 3. Iniciar Gnirehtet

Abrir PowerShell en la carpeta donde se extrajo Gnirehtet:

```powershell
cd "$env:USERPROFILE\Downloads\gnirehtet-rust-win64"
.\gnirehtet.exe run
```

El comando `run` inicia el relay, instala el cliente si es necesario y levanta el túnel. Mantener esa ventana abierta mientras se utiliza la conexión.

En Android puede aparecer una solicitud para configurar una conexión VPN. Aceptarla para permitir que Gnirehtet enrute el tráfico.

## 4. Salida esperada

Durante la práctica se observó:

```text
Relay server started
Installing gnirehtet client...
Success
Starting client...
Client #0 connected
```

Esto confirma que el cliente se instaló y se conectó al relay. No confirma por sí solo que exista navegación completa.

## 5. Comprobar el túnel ADB

Con Gnirehtet ejecutándose, abrir una segunda ventana de PowerShell y ejecutar:

```powershell
adb reverse --list
```

La asociación esperada es:

```text
localabstract:gnirehtet tcp:31416
```

Si no aparece, verificar que el proceso `run` sigue activo y que ADB mantiene el teléfono autorizado. El README oficial también documenta el comando `gnirehtet tunnel` para establecer el túnel por separado; no es necesario ejecutarlo adicionalmente si `run` ya lo creó correctamente.

## 6. Comprobaciones en Android

- Verificar que Gnirehtet aparece como VPN activa (puede mostrarse el icono de llave).
- Confirmar que no hay otra VPN activa que compita por la conexión.
- Revisar **DNS privado**. Para aislar problemas, probar temporalmente con Automático.
- Abrir un sitio HTTP de prueba y después un sitio HTTPS.
- Volver a la configuración original después de la prueba.

## 7. Detener la conexión

En la ventana donde corre `gnirehtet.exe run`, pulsar:

```text
Ctrl + C
```

Desconectar el cable solo después de detener el proceso, si se desea finalizar la sesión.

## 8. Diagnóstico de conectividad desde Windows

En otra ventana de PowerShell:

```powershell
Test-NetConnection google.com -Port 443
Test-NetConnection neverssl.com -Port 80
Test-NetConnection neverssl.com -Port 443
Test-NetConnection 57.145.28.3 -Port 443
```

Registrar el valor `TcpTestSucceeded` de cada prueba. Un resultado correcto desde Windows no garantiza que el tráfico reenviado por Gnirehtet llegue al destino.

## 9. Resultado real de esta práctica

| Prueba | Resultado |
|---|---|
| Windows → google.com:443 | `True` |
| Navegación del Redmi A5 a neverssl.com | No |
| VPN o proxy en Windows | No |
| ADB detecta el Redmi A5 | Sí, `device` |
| Cliente Gnirehtet instalado | Sí |
| Cliente Gnirehtet conectado al relay | Sí |
| Navegación del teléfono por Gnirehtet | No confirmada / falla |

Se registraron conexiones TCP/UDP y errores de lectura como `TimedOut` (error de Windows 10060). La causa todavía no se ha aislado.

## 10. Consideraciones técnicas

- Gnirehtet transporta tráfico IPv4; no debe asumirse que el tráfico IPv6 se comportará igual.
- Una VPN existente o la configuración de DNS privado pueden interferir con la prueba.
- Un firewall o software de seguridad puede filtrar tráfico, pero no debe desactivarse completamente como primer recurso.
- La versión Rust es una de las implementaciones disponibles en el proyecto oficial. La implementación Java puede servir como prueba comparativa si el problema persiste.
- No publicar registros que contengan datos privados, identificadores sensibles o información de red que no se desee divulgar.

## Referencia oficial

https://github.com/Genymobile/gnirehtet
