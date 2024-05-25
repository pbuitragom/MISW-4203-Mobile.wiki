# Informe Final de Análisis de Desempeño - Sprint 3 - Iteración 3 en Vinilos

## Tabla de Contenidos
- [Introducción](#introducción)
- [Estrategia de Análisis de Desempeño](#estrategia-de-análisis-de-desempeño)
  - [Objetivos del Análisis](#objetivos-del-análisis)
  - [Escenarios Analizados](#escenarios-analizados)
  - [Herramientas Utilizadas](#herramientas-utilizadas)
    - [Profiling](#profiling)
    - [Carga de Trabajo](#carga-de-trabajo)
    - [Caché](#caché)
- [Resultados del Análisis](#resultados-del-análisis)
  - [Optimización de Recursos](#optimización-de-recursos)
  - [Impacto en la UI](#impacto-en-la-ui)
  - [Reducción de ANRs](#reducción-de-anrs)
- [Accesibilidad](#accesibilidad)
  - [Pruebas de Accesibilidad con Firebase](#pruebas-de-accesibilidad-con-firebase)
  - [Pruebas de Reconocimiento](#pruebas-de-reconocimiento)
- [Conclusiones](#conclusiones)
- [Referencias](#referencias)

## Introducción
Este informe detalla el análisis de desempeño realizado en la aplicación móvil Vinilos para optimizar su rendimiento y ofrecer una experiencia de usuario fluida. El análisis incluyó la identificación de cuellos de botella en el procesamiento de imágenes, acceso a la red y manejo de almacenamiento, junto con la implementación de soluciones específicas para cada problema identificado.

## Estrategia de Análisis de Desempeño

### Objetivos del Análisis
- Identificar operaciones que causen bloqueos en la interfaz de usuario (UI).
- Reducir errores "Application Not Responding" (ANRs).
- Optimizar el uso de memoria y reducir el tiempo de carga.
- Mejorar la experiencia general del usuario mediante la implementación de buenas prácticas en el manejo de hilos, co-rutinas y caché.

### Escenarios Analizados
- **Carga de Datos en la Interfaz:** Cómo afecta la carga masiva de datos al rendimiento general.
- **Scroll de Listas:** Efecto de la carga progresiva de imágenes y datos al navegar por las listas de álbumes y artistas.
- **Eventos Holder Pattern:** Evaluación del uso de patrones para mejorar la eficiencia en eventos de clic y navegación.

### Herramientas Utilizadas

#### Profiling
Se utilizaron las siguientes herramientas para identificar problemas de rendimiento:
- **Android Studio Profiler:** Para identificar los picos en el uso de CPU, memoria y otros recursos durante la ejecución de la aplicación.
- **Firebase Performance Monitoring:** Para monitorear el rendimiento de la aplicación en dispositivos reales.

#### Carga de Trabajo
Para simular la carga de trabajo, se usaron:
- **Firebase Test Lab:** Pruebas remotas en dispositivos reales para evaluar el comportamiento en diversas configuraciones.

#### Caché
Se implementaron las siguientes soluciones de caché:
- **Glide/Picasso:** Manejo eficiente de imágenes mediante el uso de librerías de caché.
- **Room:** Almacenamiento local usando Room para reducir las llamadas a la API.

## Resultados del Análisis

### Análisis General Coleccionistas
Se realizó un análisis de la actividad `collector.view.CollectorActivity` para identificar el uso de la CPU al cargar coleccionistas. Inicialmente, se observó un uso elevado de la CPU debido a la carga de más de 10,000 registros desde el endpoint. Se ha utilizado la experiencia anterior de análisis en `album.view.AlbumActivity`s para mejorar y optimizar el desarrollo, reduciendo significativamente el uso de la CPU en esta actividad.

![alt text](image.png)

1. **Uso de CPU:**
   - La gráfica en la parte superior muestra la utilización de la CPU a lo largo del tiempo. Los picos elevados indican momentos de alta actividad del procesador. Esto sugiere que hay periodos donde se están realizando tareas intensivas en cuanto a procesamiento.

2. **Interacción:**
   - Se está monitoreando la actividad específica `collector.view.CollectorActivity`.

3. **Marcos Inestables (Janky Frames):**
   - No hay marcos inestables marcados, lo cual es positivo y sugiere que la animación o desplazamiento es fluido. Esto indica que la actividad no está causando problemas visibles en el rendimiento del interfaz de usuario.

4. **Hilos (Threads):**
   - Se muestran múltiples hilos, con un enfoque particular en `niandes.vinilos`, que es el hilo encargado del manejo de la información obtenida desde el request.
   - El hilo `RenderThread` también se está monitoreando, para validar cómo se está cargando esta información en la vista.

**Estados del Hilo (Thread States):**

- **Sleeping (Durmiendo):** 85.24% del tiempo (78.44 ms).
- **Running (Ejecutándose):** 11.87% del tiempo (10.92 ms).
- **Runnable (Ejecutable):** 2.89% del tiempo (2.66 ms).

Como se puede observar, el hilo pasa la mayor parte del tiempo en estado de "Sleeping" (durmiendo), lo que puede indicar que el sistema está esperando por operaciones de entrada/salida (I/O) o que hay una optimización en el uso del CPU al no estar constantemente activo.

### Análisis General de Detalle Coleccionista:

![alt text](image-1.png)

**Actividad Analizada:**
`collector.view.CollectorDetailActivity`

**Resumen del Análisis:**

1. **Uso de CPU:**
   - La gráfica en la parte superior muestra la utilización de la CPU a lo largo del tiempo. Los picos elevados indican momentos de alta actividad del procesador. Esto sugiere que hay periodos donde se están realizando tareas intensivas en cuanto a procesamiento.
   - Se realizó un análisis de la actividad `collector.view.CollectorDetailActivity` para identificar el uso de la CPU al cargar detalles de coleccionistas. Inicialmente, se observó un uso elevado de la CPU debido a la carga de datos detallados desde el endpoint.

2. **Interacción:**
   - Se está monitoreando la actividad específica `collector.view.CollectorDetailActivity`.

3. **Marcos Inestables (Janky Frames):**
   - No hay marcos inestables marcados, lo cual es positivo y sugiere que la animación o desplazamiento es fluido. Esto indica que la actividad no está causando problemas visibles en el rendimiento del interfaz de usuario.

4. **Hilos (Threads):**
   - Se muestran múltiples hilos, con un enfoque particular en `niandes.vinilos`, que es el hilo encargado del manejo de la información obtenida desde el request.
   - El hilo `RenderThread` también se está monitoreando, para validar cómo se está cargando esta información en la vista.

**Estados del Hilo (Thread States):**

- **Runnable (Ejecutable):** 56.95% del tiempo (77.86 ms).
- **Sleeping (Durmiendo):** 24.36% del tiempo (33.93 ms).
- **Running (Ejecutándose):** 17.44% del tiempo (23.85 ms).
- **Waiting (Esperando):** 1.26% del tiempo (1.72 ms).

Como se puede observar, el hilo pasa la mayor parte del tiempo en estado de "Runnable" (ejecutable), lo que indica que está listo para ser ejecutado por la CPU pero está esperando su turno, y en estado de "Sleeping" (durmiendo), lo que puede indicar que el sistema está esperando por operaciones de entrada/salida (I/O) o que hay una optimización en el uso del CPU al no estar constantemente activo.

**Eventos de Ejecución más Largos (Top 10):**

- Los eventos más largos en términos de duración total y de CPU son operaciones relacionadas con la creación y manipulación de vistas (e.g., `activity`, `perform`, `traversal`), lo cual es común en actividades que manejan un `RecyclerView` o similar.


El análisis sugiere que la actividad `collector.view.CollectorDetailActivity` maneja eficientemente la carga de datos sin causar problemas significativos de rendimiento visibles al usuario. La mayoría del tiempo del hilo está en estado de "Runnable" y "Sleeping", lo que puede indicar un buen manejo de la entrada/salida y una optimización general en el uso de la CPU. Sin embargo, es importante seguir monitoreando estos valores en diferentes escenarios de uso para asegurar un rendimiento consistente.

### Análisis General de CollectorCreateActivity:

**Actividad Analizada:**
`collector.view.CollectorCreateActivity`

![alt text](image-2.png)

**Resumen del Análisis:**

1. **Uso de CPU:**
   - La gráfica en la parte superior muestra la utilización de la CPU a lo largo del tiempo. Los picos elevados indican momentos de alta actividad del procesador. Esto sugiere que hay periodos donde se están realizando tareas intensivas en cuanto a procesamiento.
   - Se realizó un análisis de la actividad `collector.view.CollectorCreateActivity` para identificar el uso de la CPU al crear coleccionistas. Inicialmente, se observó un uso elevado de la CPU debido a las operaciones de creación y manipulación de datos.

2. **Interacción:**
   - Se está monitoreando la actividad específica `collector.view.CollectorCreateActivity`.

3. **Marcos Inestables (Janky Frames):**
   - No hay marcos inestables marcados, lo cual es positivo y sugiere que la animación o desplazamiento es fluido. Esto indica que la actividad no está causando problemas visibles en el rendimiento del interfaz de usuario.

4. **Hilos (Threads):**
   - Se muestran múltiples hilos, con un enfoque particular en `niandes.vinilos`, que es el hilo encargado del manejo de la información obtenida desde el request.
   - El hilo `RenderThread` también se está monitoreando, para validar cómo se está cargando esta información en la vista.

**Estados del Hilo (Thread States):**

- **Sleeping (Durmiendo):** 66.12% del tiempo (19.77 s).
- **No thread (Sin hilo):** 14.61% del tiempo (4.37 s).
- **Runnable (Ejecutable):** 1.49% del tiempo (417.04 ms).
- **Running (Ejecutándose):** 0.92% del tiempo (274.9 ms).
- **Waiting (Esperando):** 0.07% del tiempo (20.54 ms).

Como se puede observar, el hilo pasa la mayor parte del tiempo en estado de "Sleeping" (durmiendo), lo que puede indicar que el sistema está esperando por operaciones de entrada/salida (I/O) o que hay una optimización en el uso del CPU al no estar constantemente activo.

**Eventos de Ejecución más Largos (Top 10):**

- Los eventos más largos en términos de duración total y de CPU son operaciones relacionadas con la creación y manipulación de vistas (e.g., `activity`, `perform`, `traversal`), lo cual es común en actividades que manejan un `RecyclerView` o similar.

El análisis sugiere que la actividad `collector.view.CollectorCreateActivity` maneja eficientemente la creación de datos sin causar problemas significativos de rendimiento visibles al usuario. La mayoría del tiempo del hilo está en estado de "Sleeping", lo que puede indicar un buen manejo de la entrada/salida y una optimización general en el uso de la CPU. Sin embargo, es importante seguir monitoreando estos valores en diferentes escenarios de uso para asegurar un rendimiento consistente.

### Análisis de la aplicación haciendo uso de Test Lab Firebase

![alt text](image-3.png)

**Resumen de Resultados de la Prueba**
- **Nombre de la Prueba:** Prueba Robo
- **Fecha y Hora:** 25/5/24, 3:47 a.m.
- **Resultado General:** Correcta
- **Errores:** 0
- **Pruebas Correctas:** 9
- **Total de Dispositivos:** 9

**Detalles de los Dispositivos**

- **Pixel 5**
  - **Nivel de API:** 30
  - **Configuración Regional:** Inglés (Estados Unidos)

- **F-01L**
  - **Nivel de API:** 27
  - **Configuración Regional:** Inglés (Estados Unidos)

- **AQUOS sense2 SH-01L**
  - **Nivel de API:** 28
  - **Configuración Regional:** Inglés (Estados Unidos)

- **Galaxy Note9**
  - **Nivel de API:** 29
  - **Configuración Regional:** Inglés (Estados Unidos)

- **Galaxy Tab A (2016)**
  - **Nivel de API:** 27
  - **Configuración Regional:** Inglés (Estados Unidos)

- **Galaxy A03s**
  - **Nivel de API:** 33
  - **Configuración Regional:** Inglés (Estados Unidos)

- **Pixel 7**
  - **Nivel de API:** 33
  - **Configuración Regional:** Inglés (Estados Unidos)

- **Galaxy Z Fold4**
  - **Nivel de API:** 33
  - **Configuración Regional:** Inglés (Estados Unidos)

- **Nokia 1**
  - **Nivel de API:** 27
  - **Configuración Regional:** Inglés (Estados Unidos)


# Pruebas sobre API 30

![alt text](image-4.png)

Resultados de las Pruebas de Firebase Test Lab sobre API 30

### Dispositivos probados con API 30:

**Pixel 5**
- **Configuración Regional:** Inglés (Estados Unidos)
- **Duración de Rastreo:** 5 min 8 s
- **Acciones Realizadas:** 209
- **Actividades Exploradas:** 7
- **Pantallas Exploradas:** 31

## Detalles de la Prueba Robo en Pixel 5

- **Duración de Rastreo:** 5 min
- **Estadísticas de Rastreo:**
  - **Acciones Realizadas:** 209
  - **Actividades Exploradas:** 7
  - **Pantallas Exploradas:** 31

### Gráfico de Rastreo (Fracción):
- **Inicio:** START_SCREEN
- **Actividades Visitadas:**
  - CollectorActivity-4
  - CollectorActivity-6
  - CollectorDetailActivity-10
  - CollectorDetailActivity-11
  - CreateCollectorActivity-10
  - CreateCollectorActivity-11
- **Acciones Realizadas:**
  - LONG_CLICK en More options
  - ELEMENT_CLICK en Search
  - ELEMENT_CLICK en Clear query
  - ELEMENT_INPUT en Search src_text
  - ELEMENT_CLICK en ListMenuItemView[0]
  - ELEMENT_INPUT en id/editTextEmail
  - ELEMENT_INPUT en id/editTextPhone
  - ELEMENT_CLICK en Save
  - BACK en CreateCollectorActivity

### Análisis de Desempeño en Pixel 5

![alt text](image-7.png)

**CPU (Porcentaje):**

- **Promedio de Uso:** Variable, con picos regulares entre 5% y 10%, y algunos picos más altos alcanzando cerca del 15%.
- **Estabilidad:** Fluctuaciones regulares durante la duración de la prueba, indicando una actividad constante de la aplicación.

**Memoria (KiB):**

- **Inicio:** Aproximadamente 50 KiB.
- **Incremento:** Subida gradual hasta cerca de 200 KiB.
- **Estabilidad:** Posterior a un pequeño incremento, la memoria se mantiene estable con un pequeño decremento hacia el final de la prueba.
- **Reducción:** Al finalizar la prueba, la memoria retorna a un valor cercano al inicial.

**Red (Bytes/s):**

- **Frecuencia de Red Recibida:** Picos notables alrededor de los 30 segundos, con varias transmisiones pequeñas durante la prueba.
- **Frecuencia de Red Enviada:** Generalmente baja, con actividad mínima a lo largo de la prueba.

### Análisis de Desempeño en AQUOS sense2 SH-01L

![alt text](image-8.png)

**CPU (Porcentaje):**

- **Promedio de Uso:** Variable, con picos regulares entre 5% y 15%, y algunos picos más altos alcanzando cerca del 20%.
- **Estabilidad:** Fluctuaciones regulares durante la duración de la prueba, indicando una actividad constante de la aplicación.

**Memoria (KiB):**

- **Inicio:** Aproximadamente 50 KiB.
- **Incremento:** Subida gradual hasta cerca de 200 KiB.
- **Estabilidad:** Posterior a un pequeño incremento, la memoria se mantiene estable con un pequeño decremento hacia el final de la prueba.
- **Reducción:** Al finalizar la prueba, la memoria retorna a un valor cercano al inicial.

**Red (Bytes/s):**

- **Frecuencia de Red Recibida:** Picos notables alrededor de los 30 segundos, con varias transmisiones pequeñas durante la prueba.
- **Frecuencia de Red Enviada:** Generalmente baja, con actividad mínima a lo largo de la prueba.


# Pruebas sobre API 33

![alt text](image-6.png)

Resultados de las Pruebas de Firebase Test Lab sobre API 33

### Dispositivos probados con API 33:

**Galaxy A03s**
- **Configuración Regional:** Inglés (Estados Unidos)
- **Duración de Rastreo:** 5 min 11 s
- **Acciones Realizadas:** 147
- **Actividades Exploradas:** 7
- **Pantallas Exploradas:** 32

## Detalles de la Prueba Robo en Galaxy A03s

- **Duración de Rastreo:** 5 min 1 s
- **Estadísticas de Rastreo:**
  - **Acciones Realizadas:** 147
  - **Actividades Exploradas:** 7
  - **Pantallas Exploradas:** 32

### Gráfico de Rastreo(Fracción):
- **Inicio:** START_SCREEN
- **Actividades Visitadas:**
  - CollectorActivity-4
  - CollectorActivity-6
  - CollectorDetailActivity-10
  - CollectorDetailActivity-11
  - CreateCollectorActivity-10
  - CreateCollectorActivity-11
- **Acciones Realizadas:**
  - LONG_CLICK en More options
  - ELEMENT_CLICK en Search
  - ELEMENT_CLICK en Clear query
  - ELEMENT_INPUT en Search src_text
  - ELEMENT_CLICK en ListMenuItemView[0]
  - ELEMENT_INPUT en id/editTextEmail
  - ELEMENT_INPUT en id/editTextPhone
  - ELEMENT_CLICK en Save
  - BACK en CreateCollectorActivity

### Análisis de Desempeño en Galaxy A03s

![alt text](image-9.png)

**CPU (Porcentaje):**

- **Promedio de Uso:** Variable, con picos regulares entre 5% y 15%, y algunos picos más altos alcanzando cerca del 20%.
- **Estabilidad:** Fluctuaciones regulares durante la duración de la prueba, indicando una actividad constante de la aplicación.

**Memoria (KiB):**

- **Inicio:** Aproximadamente 50 KiB.
- **Incremento:** Subida gradual hasta cerca de 200 KiB.
- **Estabilidad:** Posterior a un pequeño incremento, la memoria se mantiene estable con un pequeño decremento hacia el final de la prueba.
- **Reducción:** Al finalizar la prueba, la memoria retorna a un valor cercano al inicial.

**Red (Bytes/s):**

- **Frecuencia de Red Recibida:** Picos notables alrededor de los 30 segundos, con varias transmisiones pequeñas durante la prueba.
- **Frecuencia de Red Enviada:** Generalmente baja, con actividad mínima a lo largo de la prueba.

## Referencias
1. [Tutorial de Profiling](https://thesoftwaredesignlab.github.io/SE4MACodelabs/android-profiling/index.html#0)
2. [Pruebas con Firebase](https://thesoftwaredesignlab.github.io/SE4MACodelabs/monkey-rip-tests/index.html#0)
3. [Glide](https://bumptech.github.io/glide/)
4. [Room](https://developer.android.com/training/data-storage/room)
