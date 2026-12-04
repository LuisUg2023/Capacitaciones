# 06. Diagnóstico y solución de problemas

## Objetivo

Aislar la causa cuando ADB detecta el teléfono y Gnirehtet conecta su cliente, pero Android no consigue navegar usando la conexión del PC.

## 1. Orden de diagnóstico

Seguir este orden para no modificar varias variables al mismo tiempo.

### Paso 1. Confirmar Internet en Windows

```powershell
Test-NetConnection google.com -Port 443
```

Revisar:

```text
TcpTestSucceeded : True
```

Un resultado True demuestra que Windows puede establecer esa conexión TCP concreta. No garantiza acceso a todos los destinos.

### Paso 2. Comprobar destinos adicionales

```powershell
Test-NetConnection neverssl.com -Port 80
Test-NetConnection neverssl.com -Port 443
Test-NetConnection 57.145.28.3 -Port 443
```

Registrar cada resultado. Si fallan también desde Windows, investigar conectividad, filtrado o ruta del anfitrión antes de atribuir el problema al teléfono.

### Paso 3. Confirmar ADB

```powershell
adb devices
```

El teléfono debe aparecer como `device`.

### Paso 4. Confirmar reverse port forwarding

Con Gnirehtet activo:

```powershell
adb reverse --list
```

Asociación esperada:

```text
localabstract:gnirehtet tcp:31416
```

### Paso 5. Revisar VPN y DNS en Android

1. Abrir Ajustes → VPN.
2. Verificar si Gnirehtet está conectado.
3. Desconectar otras VPN durante la prueba.
4. Revisar Ajustes → DNS privado y probar Automático temporalmente.
5. Volver a iniciar Gnirehtet y probar navegación.

Las rutas exactas de los menús varían por versión de Android y fabricante.

## 2. Reiniciar la sesión de Gnirehtet

1. En la ventana de Gnirehtet, pulsar Ctrl+C.
2. Comprobar que el teléfono continúa autorizado:

```powershell
adb devices
```

3. Iniciar nuevamente:

```powershell
.\gnirehtet.exe run
```

4. Aceptar el diálogo VPN si Android lo solicita.
5. Revisar `adb reverse --list`.
6. Probar navegación.

No ejecutar simultáneamente varias instancias del relay.

## 3. Interpretación de errores

| Síntoma | Qué indica / qué revisar |
|---|---|
| `unauthorized` | Falta aceptar autorización USB |
| `offline` | Comunicación ADB inestable |
| No existe regla en `adb reverse --list` | El reenvío ADB no quedó establecido |
| Cliente conectado, sin navegación | Revisar VPN, DNS, reenvío y conectividad de destinos |
| `TimedOut` / error 10060 | La conexión TCP no recibió respuesta dentro del tiempo esperado; no identifica por sí solo la causa |
| Windows navega y Android no | Comparar el trayecto de red del anfitrión con el tráfico reenviado |

## 4. Matriz de resultados de la práctica

| Verificación | Resultado documentado |
|---|---|
| Windows → google.com:443 | True |
| Navegación Redmi → neverssl.com | No |
| VPN/proxy en Windows | No |
| ADB | Dispositivo autorizado |
| Gnirehtet | Cliente conectado al relay |
| Navegación Android por túnel | Pendiente de resolver |

### Pruebas pendientes

- [ ] Resultado de `Test-NetConnection neverssl.com -Port 80`.
- [ ] Resultado de `Test-NetConnection neverssl.com -Port 443`.
- [ ] Resultado de `Test-NetConnection 57.145.28.3 -Port 443`.
- [ ] Salida de `adb reverse --list`.
- [ ] Estado de VPN Gnirehtet en el Redmi A5.
- [ ] Configuración de DNS privado del teléfono.
- [ ] Prueba comparativa con la implementación Java de Gnirehtet, si sigue siendo necesaria.

## 5. Qué no hacer como primera medida

- No desactivar permanentemente Microsoft Defender Firewall.
- No desactivar el antivirus completo.
- No instalar APK de fuentes no verificadas.
- No ejecutar comandos de red desconocidos como administrador.
- No modificar simultáneamente DNS, firewall, rutas y VPN: se perdería la trazabilidad del diagnóstico.

Si la evidencia apunta a un bloqueo del firewall, evaluar una regla específica y limitada para el ejecutable y el tráfico necesario, en lugar de apagar toda la protección.

## 6. Formato para documentar nuevas pruebas

Copiar y completar:

```text
Fecha:
Windows tiene Internet:
google.com:443:
neverssl.com:80:
neverssl.com:443:
57.145.28.3:443:
ADB devices:
adb reverse --list:
Gnirehtet conectado en Android:
Otra VPN activa:
DNS privado:
Navegación desde Android:
Errores observados:
```

## 7. Criterio de cierre

No marcar como solucionado hasta comprobar navegación real desde Android, tanto por HTTP como por HTTPS, y verificar que la conexión se mantiene después de reiniciar la sesión de Gnirehtet.

## Referencias

- https://github.com/Genymobile/gnirehtet
- https://developer.android.com/tools/adb
- https://developer.android.com/studio/run/emulator
