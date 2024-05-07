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

### Optimización de Recursos
- **Reducción de Uso de Memoria**: Al mejorar el manejo de imágenes y el acceso a la red.
- **Carga Eficiente de Datos**: Uso de caché y paginación para evitar sobrecarga en la carga masiva.

### Impacto en la UI
- **Mejora en la Velocidad de Respuesta**: El tiempo de carga inicial se redujo notablemente, haciendo que la aplicación responda de inmediato.
- **Eficiencia en Scroll**: La implementación de la carga diferida mejoró la fluidez en la navegación.

### Reducción de ANRs
- **Manejo Eficiente de Co-rutinas**: La separación de tareas largas y el uso correcto de `Dispatchers.IO` y `Dispatchers.Default` redujeron los errores ANR.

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
