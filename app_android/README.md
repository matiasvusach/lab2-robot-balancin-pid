# Balancín 32 · Android 1.1.2

El proyecto admite el protocolo anterior de `Balancin_32mm_Final.ino.txt` y la [revisión de main.cpp del 20 de diciembre de 2026](https://github.com/lubravo000/BALANCIN/blob/main/src/balancin/main.cpp). La APK solo instala la app Android. No modifica el programa del ESP32. La revisión consultada tiene SHA-256 `9c33ff209c2e559bff668d3d532a2a4748b69558792b00b099375c4eff37ad40`.

## 1. Abrir en Android Studio

1. Descarga o clona el repositorio y localiza la carpeta `app_android/`.
2. En Android Studio elige **File → Open** y selecciona esa carpeta. En ella encontrarás `settings.gradle`, `gradlew.bat` y el módulo `app/`.
3. Espera a que termine la sincronización de Gradle. La primera vez hace falta internet para descargar las dependencias. El proyecto usa Android SDK Platform 35, Gradle 8.9 y Android Gradle Plugin 8.7.3. Se compiló con JDK 17. Si falta el SDK, instálalo desde SDK Manager. Si hay un problema de versión de Java, selecciona JDK 17 en Gradle JDK.
4. Elige el módulo **app** y un emulador o teléfono con Android 8 o posterior y WebView actualizado. Pulsa **Run ▶**. Para probar el enlace serie utiliza un Android físico.
5. Para instalar la prueba sin compilar, descarga [Balancin32.apk](instalable/Balancin32.apk). Es una compilación de depuración. En tu computador, Android Studio firmará con su propia clave. Si aparece un conflicto de firmas, exporta cualquier registro y desinstala esa versión de prueba antes de instalar la compilación local.

En Windows puedes verificar y generar una APK con `gradlew.bat testDebugUnitTest assembleDebug`. En Linux o macOS usa `sh gradlew testDebugUnitTest assembleDebug`. El archivo nuevo aparece en `app/build/outputs/apk/debug/app-debug.apk`. La copia de la carpeta instalable no cambia automáticamente.

## 2. Probar sin encender el robot

La app abre sin conexión, con los mandos deshabilitados. Pulsa **Conectar** para usar BALANCIN o **Iniciar simulación** para cargar un ejemplo local. Pulsa **Salir de la simulación** para volver al inicio. Los números de esta vista son ficticios. La simulación permite probar los controles y el registro, sin predecir la estabilidad ni validar las ganancias del robot real.

- Mantén pulsado **Avanzar** y luego suéltalo. Observa la velocidad. Repite con **Retroceder**.
- Pulsa **STOP** y comprueba que se bloqueen ambos botones. Practica con **Calibrar** y luego **Activar motores**.
- En **Datos**, pulsa **Grabar**, cambia de gráfico, finaliza y guarda el CSV. Pausar la gráfica mantiene la recepción de datos.
- En la carpeta `guia` hay una captura inicial y cuatro capturas de práctica. También puedes abrir `app/src/main/assets/index.html` en un navegador para revisar el diseño sin compilar.

## 3. Antes de conectar motores

Compara estos datos con el programa que cargaste en tu ESP32. La app detecta las funciones por los mensajes que recibe. El montaje de la IMU debe verificarse físicamente.

| Parámetro inicial | .ino anterior | main.cpp del 20 de diciembre |
| --- | --- | --- |
| Eje y signos de la IMU | 1 / −1 / −1 | 0 / +1 / +1 |
| PID angular | 16,5 / 450 / 0,005 | 16,5 / 450 / 0,03 |
| PI de velocidad | 6 / 3,14 | 9 / 3,14 |
| Límite del PI | 0,6° | 2° |
| PWM mínimo izquierdo y derecho | 30 / 30 | 18 / 27 |
| Seguimiento | Sin soporte | PD de 3 y 4,5 con límite de 0,5 V y signo +1 |

El ensayo 2 duró 95,9 s, redondeado a 96 s en el resumen, sin PI de velocidad ni AUTOTRIM. Su RMS fue 0,76° y el pico absoluto 2,8°. Copiar las ganancias no reproduce por sí solo ese montaje ni ese resultado. El intento de Kd = 0,1 fue rechazado. Es un valor pendiente de ensayo.

## 4. Enlace real por Bluetooth clásico

- Sujeta el robot y deja las ruedas libres en un soporte de prueba. Ten a mano el corte físico de alimentación. No dependas del celular como única protección. Verifica los signos de la IMU, motores y encoders con el equipo antes de armar. Evita enviar órdenes simultáneas por USB y Bluetooth.
- En Ajustes de Android, vincula el dispositivo con el nombre **BALANCIN**. En la app pulsa **Conectar**, acepta el permiso de dispositivos cercanos si se solicita y elige el equipo vinculado. El panel usa Bluetooth clásico SPP con comandos ASCII y salto de línea. No usa internet, WiFi ni ubicación.
- Al conectar se envían `TELEM 1` y `STATUS`. El panel no activa los motores ni carga ajustes automáticamente. Espera que aparezcan datos reales y comprueba que el giro y el ángulo sean coherentes con el movimiento de la placa.
- Con los motores desarmados, mantén la estructura vertical e inmóvil. Pulsa **Calibrar** y espera la confirmación. Son 400 muestras a 200 Hz. CAL devuelve TRIM a cero. Si falla, revisa el montaje y la orientación antes de repetir.
- Para la **conducción** hay que confirmar los encoders en cada arranque. Si se verificaron 1440 cuentas por vuelta y signos −1 y +1, usa **Preparar encoders y velocidad**. La app solicita `CPR 1440 1440`, después `ESIGN -1 1` y por último `VEL 0`. Comprueba los campos devueltos. Para valores diferentes usa los apartados CPR y ESIGN de Ajustes PID y pulsa **Activar PI con VEL 0**.
- Para ensayos solo de equilibrio, deja el PI desactivado. Si ya estaba activo, con el robot desarmado selecciona **Desactivar PI de velocidad**. En este modo no se habilitan las flechas.
- **Activar motores** requiere confirmación y postura adecuada. La placa autoriza el armado. La app usa un margen de menos de 6° respecto a la referencia en reposo y menos de 17,18 °/s. Evita armar si desconoces la polaridad de la realimentación.
- Avance y retroceso usan una consigna firmada de 0,01 a 0,20 m/s. El valor inicial del selector es 0,05 m/s. Soltar el botón solicita `VEL 0`, que mantiene activo el lazo de equilibrio. **STOP desarma y puede provocar la caída del robot**. Un STOP no reanuda automáticamente la marcha.
- Al salir de la app, bloquear la pantalla o perder telemetría, se intenta enviar STOP y cerrar el enlace. Ante una desconexión física no se puede garantizar la entrega. El firmware comprueba si el cliente Bluetooth sigue conectado cuando se armó por esa vía. Su temporizador de 700 ms vigila la tarea de comunicación en la placa, no la recepción de un latido del teléfono. No actives los motores por USB esperando que esa desconexión Bluetooth los detenga.
- Haz la primera validación del enlace, signo, parada, pérdida de señal y rearme con el robot sujeto. La app no se ha probado con el hardware del grupo.

## 5. Sintonización y registro

**Leer STATUS** actualiza los valores que informó el controlador. Los campos editados se conservan para poder compararlos. **Recuperar** copia la última lectura de ese grupo. La app normaliza la coma a punto y limita los decimales a la precisión que publica STATUS. Un mensaje de recepción indica que la orden entró a la cola. Solo la comparación con STATUS da lugar al mensaje de confirmación.

El programa admite ajuste de PID, VPI, TRIM y MAXANG con el robot armado desde la app y sin pulsar avance o retroceso. Los cambios pueden desestabilizar el prototipo. Para los primeros ajustes usa el robot desarmado. CPR, ESIGN, DEAD, GAIN y RAMP se configuran con los motores detenidos. El programa de la placa conserva estos cambios en RAM, por lo que se pierden al reiniciar.

El registro se inicia manualmente y conserva hasta 15 000 muestras, unos 10 minutos si llegan 25 por segundo. Un desarme finaliza la grabación en marcha. Para una nueva prueba guarda primero el archivo anterior. Al cerrar la app los datos no guardados se pierden. En Datos, **Guardar CSV** abre el selector de archivos de Android y cierra la conexión al salir de la aplicación. La exportación usa UTF-8, separador de punto y coma y coma decimal para Excel.

- `origen` distingue simulacion y bluetooth. Se exportan tiempo relativo, los 33 campos comunes, cuatro columnas adicionales de pista y las últimas ganancias informadas. La resolución temporal de un cambio de ganancia depende de la lectura de STATUS.
- `Angulo`, `Referencia` y `Offset` se expresan en grados. `Giro` es la velocidad angular de inclinación en °/s. `P`, `I`, `D` y `Voltaje` son órdenes del control expresadas en voltios. PWM es una orden firmada. Las velocidades lineales se expresan en m/s. Comprueba las banderas de validez antes de usar valores de velocidad o RPM.
- La duración del registro incluye el tiempo previo al armado si comenzaste a grabar antes. RMS y pico consideran solo muestras con Arm igual a 1. El primero usa la raíz de la media de (ángulo − referencia)² y el segundo el máximo del valor absoluto del ángulo.

## 6. Editar desde Android Studio

En la vista **Project**, abre `app/src/main`. Las cuatro vistas comparten estos archivos.

| Archivo | Qué se edita |
| --- | --- |
| assets/index.html | Textos, botones y orden de las secciones |
| assets/panel.css | Colores, tamaños y distribución |
| assets/app.js | Interacción, gráficos y CSV |
| assets/protocol.js | Tramas, parámetros, rangos y simulación |
| java/cl/robotica/balancin32/MainActivity.java | WebView local, permisos, selección de Bluetooth y guardado |
| java/cl/robotica/balancin32/Link.java | Enlace serie, recepción y parada por pérdida de datos |
| java/cl/robotica/balancin32/Protocol.java | Validación de órdenes y tramas |
| AndroidManifest.xml | Nombre de la aplicación y permisos |

Para probar tu primera edición, busca el texto visible «Avanzar» en index.html, cámbialo por «Adelante», conserva el identificador del botón y ejecuta Run. Conserva también las etiquetas que importan panel.css, protocol.js y app.js. MainActivity las usa para integrar los archivos al cargar la pantalla.

## 7. Prueba de Pista

### Ensayo sin conectar

1. En Simulación pulsa **STOP**. En **Pista** pulsa **Sensores** para comprobar las seis barras y vuelve a pulsar para cerrar. Prueba **Calibrar 3 s** y espera a que vuelvan a estar disponibles los controles. Los valores de blanco y negro son ilustrativos.
2. Cambia el PD y revisa que la lectura muestre el cambio. Pulsa **Seguir línea** y confirma. En **Control** activa los motores simulados. **Retroceder** debe quedar bloqueado. Mantén **Avanzar** y suéltalo.
3. En **Pista** pulsa **Simular pérdida de línea**. Comprueba que indique **Sin línea** y que **Avanzar** quede bloqueado. Al restaurarla, la consigna permanece en cero hasta volver a pulsar. Para salir del modo pulsa STOP y **Volver a manual**.
4. En **Datos**, grafica el error de línea y la corrección de giro. En el CSV de 46 columnas, Linea_mm está en mm, LineaU en V y LineaVe y LineaOn son indicadores binarios. Si LineaVe vale 0, la posición queda vacía. Con el protocolo anterior las cuatro columnas quedan vacías.

### Comprobación en la placa

- Con el robot sujeto, los motores desactivados y el corte físico accesible, comprueba la recepción de 37 campos y el segundo mensaje de STATUS con LINEA, LPD y LSIGN. Con 33 campos las funciones de pista quedan bloqueadas. No se cambia el firmware desde la app.
- En **Pista**, activa **Sensores**. Desplaza la tira sobre blanco y negro y comprueba D2 a D7. La lectura normalizada debería pasar de cerca de 0 a cerca de 1. Los números inferiores son las referencias de blanco y negro. Si necesitas recalibrar, desliza cada sensor por ambos colores durante LCAL. Si aparece LCAL débil, repite la prueba y revisa los valores antes de continuar.
- Comprueba los ejes y el equilibrio con **Ejes IMU** y **Buscar equilibrio**. Cada monitor se cierra pulsando su botón otra vez. Al abrir un monitor, la app vuelve a solicitar TELEM 1. Cierra los monitores antes de armar. Verifica el resultado de cada ajuste con **Leer STATUS**.
- Primero valida en manual la calibración de la IMU, el equilibrio, el sentido de los encoders y la parada. Para seguir la línea, con motores detenidos, PI preparado y línea presente, selecciona **Seguir línea**. Verifica el sentido de corrección con el robot sujeto antes de probar sobre la pista. Si es incorrecto, detén el ensayo y revisa LSIGN y el montaje.
- **Al armar puede girar incluso con velocidad cero.** Soltar Avanzar pide VEL 0. Perder la línea durante el avance también solicita VEL 0. El firmware de referencia anula la consigna tras 0,3 s sin línea. STOP desarma pero puede conservar LINEA activo. Para el próximo ensayo, comprueba el modo antes de armar.
- La conducción es supervisada. El ESP32 dirige el giro y el operador mantiene pulsado Avanzar. Esta revisión carece de órdenes de giro manual independiente y de conexión desde Safari. El navegador solo sirve para práctica.

## 8. Verificación

Se comprobó la compilación de depuración, las seis pruebas Java del protocolo y la interfaz en Chromium con datos simulados de ambas revisiones. La validación de Bluetooth físico, sensores, signos, estabilidad, parada y respuesta en pista sigue pendiente. La simulación no modela la dinámica del robot.
