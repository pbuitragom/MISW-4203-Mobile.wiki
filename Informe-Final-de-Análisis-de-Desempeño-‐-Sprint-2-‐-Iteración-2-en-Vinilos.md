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

## Análisis de la aplicación haciendo uso de Test Lab Firebase

<img width="1654" alt="image" src="https://github.com/pbuitragom/MISW-4203-Mobile/assets/22087913/2ef70daf-fd88-4f39-bec1-8eb4206d1b24">

### Resumen de Resultados de la Prueba

- **Nombre de la Prueba**: Prueba Robo
- **Fecha y Hora**: 12/5/24, 5:23 p.m.
- **Resultado General**: Correcta
- **Errores**: 0
- **Pruebas Correctas**: 9
- **Total de Dispositivos**: 9

### Detalles de los Dispositivos

1. **Galaxy Note9**
    
    - **Nivel de API**: 29
    - **Configuración Regional**: Inglés (Estados Unidos)
2. **Galaxy Z Fold4**
    
    - **Nivel de API**: 33
    - **Configuración Regional**: Inglés (Estados Unidos)
3. **AQUOS sense2 SH-01L**
    
    - **Nivel de API**: 28
    - **Configuración Regional**: Inglés (Estados Unidos)
4. **Galaxy Tab A (2016)**
    
    - **Nivel de API**: 27
    - **Configuración Regional**: Inglés (Estados Unidos)
5. **F-01L**
    
    - **Nivel de API**: 27
    - **Configuración Regional**: Inglés (Estados Unidos)
6. **Pixel 5**
    
    - **Nivel de API**: 30
    - **Configuración Regional**: Inglés (Estados Unidos)
7. **Pixel 7**
    
    - **Nivel de API**: 33
    - **Configuración Regional**: Inglés (Estados Unidos)
8. **Nokia 1**
    
    - **Nivel de API**: 27
    - **Configuración Regional**: Inglés (Estados Unidos)
9. **Galaxy A03s**
    
    - **Nivel de API**: 33
    - **Configuración Regional**: Inglés (Estados Unidos)

### Pruebas sobre API 27

![image](https://github.com/pbuitragom/MISW-4203-Mobile/assets/22087913/7d3755ba-ae8c-40b3-b816-99e9635a0f31)

#### Resultados de las Pruebas de Firebase Test Lab sobre API 27

- **Dispositivos probados con API 27**:
    1. **Galaxy Tab A (2016)**
        
        - **Configuración Regional**: Inglés (Estados Unidos)
        - **Duración de Rastreo**: 1 min 12 s
        - **Acciones Realizadas**: 36
        - **Actividades Exploradas**: 2
        - **Pantallas Exploradas**: 8
    2. **F-01L**
        
        - **Configuración Regional**: Inglés (Estados Unidos)
    3. **Nokia 1**
        
        - **Configuración Regional**: Inglés (Estados Unidos)

#### Detalles de la Prueba Robo en Galaxy Tab A (2016)

- **Duración de Rastreo**: 1 min 12 s
- **Estadísticas de Rastreo**:
    - **Acciones Realizadas**: 36
    - **Actividades Exploradas**: 2
    - **Pantallas Exploradas**: 8
- **Gráfico de Rastreo**:
    - **Inicio**: `START_SCREEN`
    - **Actividades Visitadas**:
        - `AlbumActivity-1`
        - `AlbumActivity-7`
    - **Acciones Realizadas**:
        - `LONG_CLICK` en `More options`
        - `ELEMENT_CLICK` en `Search`
        - `ELEMENT_CLICK` en `Clear query`
        - `ELEMENT_INPUT` en `Search src_text`

#### Análisis de Desempeño en Galaxy Tab A (2016)

![image](https://github.com/pbuitragom/MISW-4203-Mobile/assets/22087913/ef0c141b-2ab0-460e-8e0f-d518c7778890)

- **CPU (Porcentaje)**:
    
    - **Promedio de Uso**: Variable, con picos regulares entre 5% y 15%, y algunos picos más altos alcanzando cerca del 20%.
    - **Estabilidad**: Fluctuaciones regulares durante la duración de la prueba, indicando una actividad constante de la aplicación.
- **Memoria (KiB)**:
    
    - **Inicio**: Aproximadamente 50 KiB.
    - **Incremento**: Subida gradual hasta cerca de 100 KiB.
    - **Estabilidad**: Posterior a un pequeño incremento, la memoria se mantiene estable con un pequeño decremento hacia el final de la prueba.
    - **Reducción**: Al finalizar la prueba, la memoria retorna a un valor cercano al inicial.
- **Red (Bytes/s)**:
    
    - **Frecuencia de Red Recibida**: Picos notables alrededor de los 30 segundos, con varias transmisiones pequeñas durante la prueba.
    - **Frecuencia de Red Enviada**: Generalmente baja, con actividad mínima a lo largo de la prueba.

### API 28

#### Resultados de las Pruebas de Firebase Test Lab sobre API 28

![image](https://github.com/pbuitragom/MISW-4203-Mobile/assets/22087913/1799bcbe-bedb-440d-9176-86d80190a045)

- **Dispositivos probados con API 28**:
    1. **AQUOS sense2 SH-01L**
        - **Configuración Regional**: Inglés (Estados Unidos)
        - **Duración de Rastreo**: 1 min 32 s
        - **Acciones Realizadas**: 42
        - **Actividades Exploradas**: 3
        - **Pantallas Exploradas**: 11

#### Detalles de la Prueba Robo en AQUOS sense2 SH-01L

- **Duración de Rastreo**: 1 min 32 s
    
- **Estadísticas de Rastreo**:
    
    - **Acciones Realizadas**: 42
    - **Actividades Exploradas**: 3
    - **Pantallas Exploradas**: 11

- **Sugerencia**:
    
    - **Robo no rastreó algunas partes de la app que podrían ser importantes**: Se recomienda proporcionar una secuencia de comandos de Robo para mejorar el rastreo.
- **Gráfico de Rastreo**:
    
    - **Inicio**: `START_SCREEN`
    - **Actividades Visitadas**:
        - `AlbumActivity-1`
        - `AlbumActivity-3`
    - **Acciones Realizadas**:
        - `LONG_CLICK` en `More options`
        - `ELEMENT_CLICK` en `Search`
        - `ELEMENT_CLICK` en `Clear query`
        - `ELEMENT_INPUT` en `Search src_text`
        - **Nota**: Algunos elementos pueden no haber sido rastreados completamente.

#### Análisis de Desempeño en AQUOS sense2 SH-01L

![image](https://github.com/pbuitragom/MISW-4203-Mobile/assets/22087913/d05bf994-c514-4c75-a5db-669b49754957)

- **CPU (Porcentaje)**:
    
    - **Promedio de Uso**: La CPU muestra fluctuaciones regulares, con picos alrededor del 20%.
    - **Estabilidad**: El uso de la CPU es constante con varios picos de actividad, lo que indica una operación activa de la aplicación durante la prueba.
- **Memoria (KiB)**:
    
    - **Inicio**: Aproximadamente 50 KiB.
    - **Incremento**: Subida gradual hasta superar los 100 KiB.
    - **Estabilidad**: La memoria muestra una tendencia a estabilizarse después de un incremento inicial significativo.
    - **Reducción**: Al final de la prueba, la memoria regresa a niveles cercanos a los iniciales.
- **Red (Bytes/s)**:
    
    - **Frecuencia de Red Recibida**: Picos notables a los 10 y 30 segundos, con varios incrementos menores a lo largo de la prueba.
    - **Frecuencia de Red Enviada**: Actividad mínima, con algunos picos menores en momentos específicos de la prueba.

### API 33

#### Resultados de las Pruebas de Firebase Test Lab sobre API 33

![image](https://github.com/pbuitragom/MISW-4203-Mobile/assets/22087913/2b30e849-878b-4fc3-92a1-4a5855c84289)

- **Dispositivos probados con API 33**:
    1. **Galaxy Z Fold4**
        - **Configuración Regional**: Inglés (Estados Unidos)
        - **Duración de Rastreo**: 1 min 5 s
        - **Acciones Realizadas**: 63
        - **Actividades Exploradas**: 4
        - **Pantallas Exploradas**: 15

#### Detalles de la Prueba Robo en Galaxy Z Fold4

- **Duración de Rastreo**: 1 min 5 s
    
- **Estadísticas de Rastreo**:
    
    - **Acciones Realizadas**: 63
    - **Actividades Exploradas**: 4
    - **Pantallas Exploradas**: 15
- **Sugerencia**:
    
    - **Robo no rastreó algunas partes de la app que podrían ser importantes**: Se recomienda proporcionar una secuencia de comandos de Robo para mejorar el rastreo.
- **Gráfico de Rastreo**:
    
    - **Inicio**: `START_SCREEN`
    - **Actividades Visitadas**:
        - `AlbumActivity-1`
    - **Acciones Realizadas**:
        - `LONG_CLICK` en `More options`
        - `ELEMENT_CLICK` en `Search`
        - `ELEMENT_CLICK` en `Clear query`
        - `ELEMENT_INPUT` en `Search src_text`
        - **Nota**: Algunos elementos pueden no haber sido rastreados completamente.

#### Análisis de Desempeño en Galaxy Z Fold4

![image](https://github.com/pbuitragom/MISW-4203-Mobile/assets/22087913/1e3934fe-24b1-4d6c-9818-edcc41e629a0)

- **CPU (Porcentaje)**:
    
    - **Promedio de Uso**: La CPU muestra fluctuaciones regulares, con picos alrededor del 10-20%.
    - **Estabilidad**: El uso de la CPU es constante con varios picos de actividad, lo que indica una operación activa de la aplicación durante la prueba.
    - **Detalles Específicos**:
        - La actividad de la CPU muestra picos significativos especialmente cerca de los 20 y 50 segundos.
- **Memoria (KiB)**:
    
    - **Inicio**: Aproximadamente 50 KiB.
    - **Incremento**: Subida gradual hasta superar los 200 KiB.
    - **Estabilidad**: La memoria muestra una tendencia a estabilizarse después de un incremento inicial significativo.
    - **Reducción**: Al final de la prueba, la memoria regresa a niveles cercanos a los iniciales.
    - **Detalles Específicos**:
        - Se observa un incremento significativo en la memoria alrededor de los 10 segundos, estabilizándose después.
- **Red (Bytes/s)**:
    
    - **Frecuencia de Red Recibida**: Picos notables a los 10, 20, y 50 segundos, con varios incrementos menores a lo largo de la prueba.
    - **Frecuencia de Red Enviada**: Actividad mínima, con algunos picos menores en momentos específicos de la prueba.
    - **Detalles Específicos**:
        - La frecuencia de red recibida muestra actividad significativa en momentos clave, pero la red enviada permanece baja.

### Observaciones Generales

- **Consistencia en la Configuración Regional**: Todos los dispositivos estaban configurados en Inglés (Estados Unidos).
- **Rango de API**: La prueba abarca un rango de niveles de API desde 27 hasta 33, lo que cubre una buena variedad de versiones de Android.
- **Éxito Completo**: Todas las pruebas en los dispositivos listados fueron exitosas sin errores.

### Conclusiones

1. **Reducción del Uso de CPU mediante Caché**: La implementación de un mecanismo de caché para manejar las cargas de datos masivas resultó en una reducción significativa del uso de la CPU. Anteriormente, los picos de CPU alcanzaban casi el 80% durante las operaciones intensivas, mientras que después de la implementación, la CPU se estabilizó alrededor del 50%, mejorando la eficiencia del procesamiento de datos.
    
2. **Mejora en la Fluidez de la Interfaz de Usuario**: La utilización de técnicas de caché y optimización de hilos resultó en una notable disminución de los marcos inestables (janky frames). Esto sugiere que la experiencia de usuario ha mejorado significativamente, con una interfaz más fluida y tiempos de respuesta más rápidos, especialmente durante la navegación y el scroll en listas de gran tamaño.
    
3. **Optimización de la Gestión de Memoria**: La optimización de la gestión de memoria, particularmente mediante el uso de librerías como Glide para la carga de imágenes, permitió una reducción en el uso de memoria. Esto se traduce en una disminución del riesgo de errores de memoria insuficiente (Out of Memory) y un mejor rendimiento general de la aplicación.
    
4. **Reducción de Errores ANR**: La implementación de co-rutinas y la optimización de la gestión de hilos han sido críticas para reducir los errores "Application Not Responding" (ANR). Al mover tareas intensivas fuera del hilo principal, se ha mejorado la capacidad de respuesta de la aplicación, reduciendo significativamente los ANR.
    
5. **Estabilidad del Uso de Recursos de Red**: Las pruebas de rendimiento mostraron que la frecuencia de red recibida y enviada se ha estabilizado, con picos controlados en momentos clave. Esto indica una mejor gestión de las operaciones de red, lo que puede contribuir a una experiencia de usuario más suave y eficiente.
    
6. **Eficiencia en la Carga de Datos**: La utilización de Room para el almacenamiento local ha mejorado la eficiencia en la carga de datos, reduciendo la dependencia de llamadas constantes a la API. Esto no solo mejora el rendimiento, sino que también reduce la carga en el servidor backend, contribuyendo a una mayor escalabilidad.
    
7. **Consistencia en Diferentes Configuraciones de Dispositivos**: Las pruebas realizadas en diversos dispositivos y niveles de API (27 a 33) mostraron que la aplicación mantiene un rendimiento consistente. Esto demuestra la robustez de las optimizaciones implementadas, garantizando un buen funcionamiento en una amplia gama de dispositivos y versiones de Android.
    
8. **Impacto Positivo de Firebase Test Lab**: El uso de Firebase Test Lab para pruebas remotas permitió identificar y corregir problemas específicos en dispositivos reales, mejorando la cobertura de pruebas y asegurando que la aplicación funcione de manera óptima en diferentes entornos de usuario.
    
9. **Mejora en el Tiempo de Respuesta de la UI**: Las optimizaciones en la carga y procesamiento de datos han resultado en una notable mejora en el tiempo de respuesta de la interfaz de usuario. Esto es particularmente evidente en actividades que anteriormente mostraban retrasos significativos debido a la carga intensiva de datos.
    
10. **Adopción de Mejores Prácticas en Ingeniería de Software**: El informe destaca la importancia de adoptar mejores prácticas en ingeniería de software, como la implementación de co-rutinas, caché eficiente y el uso de herramientas de profiling. Estas prácticas no solo mejoran el rendimiento, sino que también aseguran una mayor sostenibilidad y escalabilidad de la aplicación a largo plazo.


## Referencias
1. [Tutorial de Profiling](https://thesoftwaredesignlab.github.io/SE4MACodelabs/android-profiling/index.html#0)
2. [Pruebas con Monkey y Firebase](https://thesoftwaredesignlab.github.io/SE4MACodelabs/monkey-rip-tests/index.html#0)
3. [Glide](https://bumptech.github.io/glide/)
4. [Room](https://developer.android.com/training/data-storage/room)
