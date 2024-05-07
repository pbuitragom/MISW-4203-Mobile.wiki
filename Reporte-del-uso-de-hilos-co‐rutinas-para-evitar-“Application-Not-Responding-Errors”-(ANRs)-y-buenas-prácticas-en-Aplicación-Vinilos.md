# Reporte del uso de hilos/co-rutinas para evitar “Application Not Responding Errors” (ANRs) y buenas prácticas en Aplicación Vinilos 

Posterior a revisión de Historia de usuarios implementadas y de Código,  detallamos las causas, análisis y correcciones realizadas como equipo para abordar los errores ANR (Application Not Responding) identificados en la aplicación móvil, cuyo APK fue proporcionado para pruebas de rendimiento. Nuestro objetivo principal fue mejorar la experiencia del usuario mitigando estos errores y optimizando el manejo de recursos.

### Sintomatología
- La aplicación muestra un mensaje de "La aplicación no responde" o similar.
- La aplicación deja de responder al tacto o las interacciones del usuario.
- Los usuarios reportan cierres inesperados o bloqueos de la aplicación.

## Problemas Identificados
1. **Operaciones Bloqueantes en el Hilo Principal:** Identificamos que ciertas operaciones de E/S y cálculos intensivos bloqueaban el hilo principal. Esto provocaba retrasos significativos en la respuesta de la interfaz de usuario, resultando en errores ANR.

2. **Gestión Inadecuada de Hilos Secundarios:** Observamos una falta de sincronización entre hilos secundarios, lo que llevó a un uso ineficiente de los recursos del dispositivo y demoras en el procesamiento de datos.

3. **Fugas de Memoria en la Carga de Recursos:** Descubrimos que las imágenes y otros recursos no se liberaban correctamente tras su uso, causando un uso excesivo de memoria.

## Análisis de las Causas
- **Ejecución de Operaciones en el Hilo Principal:** El análisis mostró que algunas operaciones de E/S, cálculos complejos y llamadas a servicios externos se ejecutaban en el hilo principal. Esto ocasionaba que la interfaz se congelara, resultando en ANRs.

- **Coordinación Insuficiente de Hilos Secundarios:** Detectamos una proliferación de hilos innecesarios y la falta de un mecanismo coordinado para gestionar el procesamiento paralelo.

- **Gestión Inadecuada de Recursos:** Las imágenes cargadas en memoria no se liberaban tras su uso, lo que agravaba el consumo de memoria.

## Soluciones Implementadas
1. **Desplazamiento de Operaciones a Hilos Secundarios:** Rediseñamos el flujo de operaciones complejas y de E/S para ejecutarlas en hilos secundarios utilizando corrutinas de Kotlin y librerías como RxJava. Esto liberó el hilo principal, permitiendo una respuesta fluida de la interfaz de usuario.

2. **Mejora de la Coordinación de Hilos:** Implementamos un gestor de hilos para coordinar las tareas asíncronas de manera eficiente. Esto redujo significativamente la creación redundante de hilos y minimizó los cuellos de botella.

3. **Sistema de Caché Eficiente:** Introdujimos un sistema de caché para reducir el número de operaciones de lectura en tiempo de ejecución, mejorando el rendimiento general.

4. **Liberación de Recursos:** Desarrollamos un mecanismo que garantiza la liberación de memoria de imágenes y otros recursos no necesarios tras su uso.


## Ejemplo de Código Corregido

### Código Original con Problema

### Código Corregido con Corutinas

### Video con evidencias de la Ejecución Corutinas

## Resultados Obtenidos
- **Reducción de Errores ANR:** Las medidas implementadas redujeron significativamente los errores ANR, mejorando la capacidad de respuesta de la aplicación.

- **Mejoras en el Rendimiento:** Las optimizaciones resultaron en un uso más eficiente de memoria y recursos del procesador, permitiendo un funcionamiento más rápido y fluido de la aplicación.

- **Experiencia de Usuario Mejorada:** La interfaz de usuario ahora responde de manera rápida a las interacciones, brindando una experiencia positiva para los usuarios finales.

## Recomendaciones Futuras
Para mantener la mejora en el rendimiento, recomendamos:
- Continuar monitoreando el rendimiento utilizando herramientas como Android Profiler.
- Revisar y optimizar periódicamente la gestión de hilos y recursos.
- Seguir actualizando el código con las mejores prácticas de corrutinas, despachadores y caching.

## Referencias
- [Documentación Oficial de Corrutinas en Kotlin](https://kotlinlang.org/docs/coroutines-overview.html)
- [Implementación de Hilos y Despachadores](https://developer.android.com/topic/libraries/architecture/coroutines)

