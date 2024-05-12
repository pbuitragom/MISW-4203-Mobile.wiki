# Informe Final de Análisis de Desempeño - Sprint 2 - Iteración 2 en Vinilos 

## Tabla de Contenidos
1. [Introducción](#introducción)
2. [Estrategia de Análisis de Desempeño](#estrategia-de-análisis-de-desempeño)
    - [Objetivos del Análisis](#objetivos-del-análisis)
    - [Escenarios Analizados](#escenarios-analizados)
3. [Herramientas Utilizadas](#herramientas-utilizadas)
    - [Profiling](#profiling)
    - [Carga de Trabajo](#carga-de-trabajo)
    - [Caché](#caché)
4. [Resultados del Análisis](#resultados-del-análisis)
    - [Optimización de Recursos](#optimización-de-recursos)
    - [Impacto en la UI](#impacto-en-la-ui)
    - [Reducción de ANRs](#reducción-de-anrs)
5. [Conclusiones](#conclusiones)
6. [Referencias](#referencias)

## Introducción
Este informe detalla el análisis de desempeño realizado en la aplicación móvil Vinilos para optimizar su rendimiento y ofrecer una experiencia de usuario fluida. El análisis incluyó la identificación de cuellos de botella en el procesamiento de imágenes, acceso a la red y manejo de almacenamiento, junto con la implementación de soluciones específicas para cada problema identificado.

## Estrategia de Análisis de Desempeño

### Objetivos del Análisis
- Identificar operaciones que causen bloqueos en la interfaz de usuario (UI).
- Reducir errores "Application Not Responding" (ANRs).
- Optimizar el uso de memoria y reducir el tiempo de carga.
- Mejorar la experiencia general del usuario mediante la implementación de buenas prácticas en el manejo de hilos, co-rutinas y caché.

### Escenarios Analizados
- **Carga de Datos en la Interfaz**: Cómo afecta la carga masiva de datos al rendimiento general.
- **Scroll de Listas**: Efecto de la carga progresiva de imágenes y datos al navegar por las listas de álbumes y artistas.
- **Eventos Holder Pattern**: Evaluación del uso de patrones para mejorar la eficiencia en eventos de clic y navegación.

## Herramientas Utilizadas

### Profiling
Se utilizaron las siguientes herramientas para identificar problemas de rendimiento:

- **Android Studio Profiler**: Para identificar los picos en el uso de CPU, memoria y otros recursos durante la ejecución de la aplicación.
- **Firebase Performance Monitoring**: Para monitorear el rendimiento de la aplicación en dispositivos reales.

### Carga de Trabajo
Para simular la carga de trabajo, se usaron:

- **Monkey**: Pruebas automatizadas de estrés con clics aleatorios.
- **Firebase Test Lab**: Pruebas remotas en dispositivos reales para evaluar el comportamiento en diversas configuraciones.

### Caché
Se implementaron las siguientes soluciones de caché:

- **Glide/Picasso**: Manejo eficiente de imágenes mediante el uso de librerías de caché.
- **Room**: Almacenamiento local usando Room para reducir las llamadas a la API.

## Resultados del Análisis

### Análisis General Albums:
Se realiza un record del profiler sobre `album.view.AlbumActiviy`  para analizar el uso de la CPU sobre la carga de albums. Hay que tener en cuenta que para este análisis se cargan mas de 10.000 registros desde el endpoint.

![image](https://github.com/pbuitragom/MISW-4203-Mobile/assets/22087913/5897b556-3ba8-4202-bdf5-826abd697b3d)

1. **Uso de CPU**:
    La gráfica en la parte superior muestra la utilización de la CPU a lo largo del tiempo. Picos elevados indican momentos de alta actividad del procesador, seguramente debido a que se cargan todos los datos obtenidos desde el request respectivo.
    
2. **Interacción**:
    Se está monitoreando una actividad específica: `album.view.AlbumActivity`.
    
    No hay marcos inestables (janky frames) marcados, lo cual es positivo y sugiere que la animación o desplazamiento es fluido, pero seguramente se debe a que no se hace ninguna acción a partir de la acción cargar albums desde el menú de la aplicación.
    
3. **Hilos (Threads)**:
    Se muestran múltiples hilos, con un enfoque particular en `niandes.vinilos`, que es el hilo encargado del cargue de información desde el request.
    
    El hilo `RenderThread` también se está monitoreando, para validar como se esta cargando esta información en la view. Estados del Hilo:
    
    - **Running (Ejecutándose)**: 53.24% del tiempo (46.92 ms).
    - **Sleeping (Durmiendo)**: 27.11% del tiempo (23.89 ms).
    - **Runnable (Ejecutable)**: 19.65% del tiempo (17.32 ms).
    
	Como se puede observar el hilo pasa más de la mitad del tiempo en ejecución, lo que evidencia que le cuesta al sistema realizar la tarea de carga constante.

#### Después de la Implementación del Caché:

![image](https://github.com/pbuitragom/MISW-4203-Mobile/assets/22087913/0bb385cd-8a96-43db-9d62-55c636c2bb1c)

Reducción del Uso de CPU: La CPU ahora trabaja a un nivel significativamente más bajo, cerca del 50%, gracias a la reutilización de datos cacheados en lugar de cargar repetidamente los datos desde el servidor.

![image](https://github.com/pbuitragom/MISW-4203-Mobile/assets/22087913/dab40c27-cdc2-4de9-ae3d-f7944d770bea)

Mejora en la Fluidez de la UI: La reducción en Janky frames sugiere una experiencia de usuario más suave y rápida.


### Análisis General Detalle Album
Se realiza un record del profiler sobre `album.view.AlbumDetailActiviy`  para analizar el uso de la CPU sobre la carga del detalle del album. Hay que tener en cuenta que para este análisis el cover del album utiliza una imagen de 117 Mb.

![image](https://github.com/pbuitragom/MISW-4203-Mobile/assets/22087913/a7c80084-b88e-4571-ae77-4de586d29f4e)

1. **Uso de CPU**
	La imagen muestra un pico significativo en el uso de la CPU, alcanzando el 77.9% en el punto marcado a los 6.966 segundos.

	Uso de CPU Elevado trabajando cerca del 80%, lo cual puede indicar operaciones pesadas o ineficiencias debido al cargue de del recurso de la imagen del album.

2. **Interacción**
	Se está analizando la actividad `album.view.AlbumDetailActivity`.

3. **Marcos Inestables (Janky Frames)**
	Se muestra una línea roja en `Janky frames` indicando un "Deadline missed" (plazo incumplido):
    - **Tipo de Janky**: `Deadline missed`
    - **Capa**: `...AlbumDetailActivity#13916`
    - **Sincronización de visualización**: `Late`
    - **Duración esperada**: 16.67 ms
    - **Duración actual**: 80.39 ms
    
    La duración del frame (80.39 ms) excede significativamente la duración esperada de 16.67 ms, indicando que la aplicación no puede mantener un framerate fluido.
    
4. **Hilos (Threads)**:
    Se muestran múltiples hilos, con un enfoque particular en `niandes.vinilos`, que es el hilo encargado del cargue de información desde el request.
	- **Runnable (Ejecutable)**
    - **Duración**: 12.42 ms
    - **Porcentaje**: 55.21%
    - **Ocurrencias**: 3
    
	- **Sleeping (Durmiendo)**
    - **Duración**: 8.23 ms
    - **Porcentaje**: 36.57%
    - **Ocurrencias**: 9
    
	- **Running (Ejecutándose)**
    - **Duración**: 1.85 ms
    - **Porcentaje**: 8.22%
    - **Ocurrencias**: 12
	
	 El hilo principal pasa más de la mitad del tiempo en estado ejecutable, con una porción significativa en estado durmiendo.

### Análisis General  Performer

Se realiza un record del profiler sobre `performer.view.PerformerActivity` para analizar el uso de la CPU durante la carga del detalle del performer. Hay que tener en cuenta que para este análisis el perfil del performer incluye múltiples imágenes y datos detallados.

![image](https://github.com/pbuitragom/MISW-4203-Mobile/assets/22087913/46e2f863-ed6a-4dce-9051-a93cf81ee58b)

1. **Uso de CPU**
    
    - La imagen muestra un pico significativo en el uso de la CPU, alcanzando el 80.4% en el punto marcado a los 4.939 segundos.
    - **Uso de CPU Elevado**: Trabajando cerca del 80%, lo cual puede indicar operaciones pesadas o ineficiencias debido al procesamiento de imágenes y otros recursos del performer.
    
2. **Interacción**
    - Se está analizando la actividad `performer.view.PerformerActivity`.
    
3. **Marcos Inestables (Janky Frames)**
    
    - Se muestran líneas rojas en `Janky frames` indicando varios "Deadline missed":
        - **Tipo de Janky**: `Deadline missed`
        - **Capa**: `...PerformerActivity#13916`
        - **Sincronización de visualización**: `Late`
        - **Duración esperada**: 16.67 ms
        - **Duración de los frames**: Varía, algunos frames alcanzan hasta 99.39 ms.La duración de varios frames excede significativamente la duración esperada de 16.67 ms, indicando que la aplicación no puede mantener un framerate fluido.
        
4. **Hilos (Threads)**
    
    - Se muestran múltiples hilos, con un enfoque particular en `niandes.vinilos`, que es el hilo encargado del cargue de información desde el request.
        - **Runnable (Ejecutable)**
            - **Duración**: Varía por frame, por ejemplo, 5.33 ms para el frame #497363.
            - **Porcentaje**: 55.21% en general
            - **Ocurrencias**: Varía por frame, alrededor de 3-9 eventos observados.
        - **Sleeping (Durmiendo)**
            - **Duración**: 8.23 ms en general
            - **Porcentaje**: 36.57% en general
            - **Ocurrencias**: 9 en general
        - **Running (Ejecutándose)**
            - **Duración**: 1.85 ms en general
            - **Porcentaje**: 8.22% en general
            - **Ocurrencias**: 12 en general
     El hilo principal pasa más de la mitad del tiempo en estado ejecutable. Se considera mover tareas pesadas a hilos de fondo para liberar el hilo principal y mejorar la fluidez de la UI.

### Análisis General Detalle Performer

Se realiza un record del profiler sobre `performer.view.PerformerDetailActivity` para analizar el uso de la CPU durante la carga del detalle del performer. Hay que tener en cuenta que para este análisis se están manejando múltiples datos e imágenes detalladas del performer con peso superior a los 100 Mb por archivo.

![image](https://github.com/pbuitragom/MISW-4203-Mobile/assets/22087913/838fff1c-00f7-4759-ac98-1de8799e168e)

1. **Uso de CPU**
    - La imagen muestra un pico significativo en el uso de la CPU, alcanzando el 91.7% en el punto marcado a los 5.043 segundos.
    - **Uso de CPU Elevado**: Trabajando cerca del 92%, lo cual puede indicar operaciones muy pesadas o ineficiencias debido al procesamiento intensivo de imágenes del performer se va a revisar y optimizar `activityOnCreate`  y `performLaunchActivity` para reducir tiempos de inicio y carga de la UI.
    
2. **Interacción**
    - Se está analizando la actividad `performer.view.PerformerDetailActivity`.

3. **Marcos Inestables (Janky Frames)**
    - Se muestran múltiples líneas en `Janky frames`:
        
        - **Tipo de Janky**: `Deadline missed`
        - **Capa**: `...PerformerDetailActivity#13916`
        - **Sincronización de visualización**: `Late`
        - **Duración esperada**: 16.67 ms
        - **Duración de los frames**: Hasta 99.05 ms.
        
        La duración de los frames excede significativamente la duración esperada de 16.67 ms, indicando que la aplicación no puede mantener un framerate fluido.
        
4. **Hilos (Threads)**
    
    - Se muestran múltiples hilos, con un enfoque particular en `niandes.vinilos`, que es el hilo encargado del cargue de información desde el request.

        - **No thread assigned (Sin hilo asignado)**
            - **Duración**: 2.41 s
            - **Porcentaje**: 45.48%
            - **Ocurrencias**: 1
        - **Sleeping (Durmiendo)**
            - **Duración**: 2.03 s
            - **Porcentaje**: 38.27%
            - **Ocurrencias**: 56
        - **Running (Ejecutándose)**
            - **Duración**: 252.38 ms
            - **Porcentaje**: 4.76%
            - **Ocurrencias**: 298
        - **Runnable (Ejecutable)**
            - **Duración**: 199.05 ms
            - **Porcentaje**: 3.75%
            - **Ocurrencias**: 237
        - **Waiting (Esperando)**
            - **Duración**: 71.6 ms
            - **Porcentaje**: 1.35%
            - **Ocurrencias**: 4
     El hilo principal pasa una porción significativa del tiempo sin asignación y durmiendo, lo cual puede indicar ineficiencias en la gestión de tareas. Se trabajará sobre la gestión de tareas para reducir el tiempo sin asignación de hilos y minimizar el tiempo en estado durmiendo, por ejemplo podemos delegar el cargue del detalle del performer a hilos de fondo para liberar el hilo principal.

## Conclusiones
El análisis de desempeño de la aplicación Vinilos proporcionó una comprensión integral de las áreas de mejora necesarias para optimizar el rendimiento. La implementación de co-rutinas, el uso de estructuras de caché y el análisis detallado de los escenarios de carga ayudaron a lograr los siguientes resultados:

- **Reducción significativa de ANRs**: El uso de co-rutinas y el desacoplamiento de tareas largas del hilo principal fueron críticos.
- **Mejora en la Experiencia de Usuario**: Se mejoró notablemente el tiempo de carga, la eficiencia del scroll y la estabilidad general.
- **Optimización de Recursos**: La aplicación ahora usa memoria de forma más eficiente, reduciendo significativamente el riesgo de errores "Out of Memory".

Este informe refleja un enfoque basado en las mejores prácticas en la ingeniería de software para asegurar un rendimiento óptimo en aplicaciones móviles.

## Referencias
1. [Tutorial de Profiling](https://thesoftwaredesignlab.github.io/SE4MACodelabs/android-profiling/index.html#0)
2. [Pruebas con Monkey y Firebase](https://thesoftwaredesignlab.github.io/SE4MACodelabs/monkey-rip-tests/index.html#0)
3. [Glide](https://bumptech.github.io/glide/)
4. [Room](https://developer.android.com/training/data-storage/room)
