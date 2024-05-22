# Informe Final de Análisis de Desempeño - Sprint 3 - Iteración 3 en Vinilos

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

### Optimización de Recursos

#### Análisis General Albums
Se realizó un análisis de la actividad `album.view.AlbumActivity` para identificar el uso de la CPU al cargar álbumes. Inicialmente, se observó un uso elevado de la CPU debido a la carga de más de 10,000 registros desde el endpoint.

- **Uso de CPU Inicial:** La CPU mostraba picos elevados durante la carga masiva de datos.
- **Después de la Implementación del Caché:** La CPU ahora trabaja a un nivel significativamente más bajo, cerca del 50%, gracias a la reutilización de datos cacheados.

![Uso de CPU - Albums](image-url)

### Impacto en la UI

#### Mejora en la Fluidez de la UI
La reducción en los marcos inestables (janky frames) sugiere una experiencia de usuario más suave y rápida.

![Fluidez de la UI](image-url)

#### Análisis General Detalle Album
Se analizó la actividad `album.view.AlbumDetailActivity` para identificar el uso de la CPU al cargar el detalle del álbum, especialmente con imágenes de gran tamaño.

- **Uso de CPU Inicial:** Picos significativos en el uso de la CPU, alcanzando el 77.9%.
- **Optimización Post-Implementación:** Reducción del uso de CPU y mejora en la fluidez de la interfaz.

![Uso de CPU - Detalle Album](image-url)

### Reducción de ANRs

#### Análisis General Performer
Se realizó un análisis de la actividad `performer.view.PerformerActivity` durante la carga del detalle del performer.

- **Uso de CPU Inicial:** Picos significativos en el uso de la CPU, alcanzando el 80.4%.
- **Optimización Post-Implementación:** Mover tareas pesadas a hilos de fondo mejoró significativamente la capacidad de respuesta de la aplicación.

![Uso de CPU - Performer](image-url)

#### Análisis General Detalle Performer
Se analizó la actividad `performer.view.PerformerDetailActivity` para identificar el uso de la CPU durante la carga del detalle del performer.

- **Uso de CPU Inicial:** Picos significativos en el uso de la CPU, alcanzando el 91.7%.
- **Optimización Post-Implementación:** Reducción de tiempos de inicio y carga de la UI mediante optimización de `activityOnCreate` y `performLaunchActivity`.

![Uso de CPU - Detalle Performer](image-url)

#### Análisis General Detalle Collector
Se realizó un análisis de la actividad `collector.view.CollectorDetailActivity` para identificar el uso de la CPU durante la carga del detalle del collector. Se tuvieron en cuenta múltiples imágenes y datos detallados del collector con peso significativo.

- **Uso de CPU Inicial:** La imagen muestra un pico significativo en el uso de la CPU, alcanzando el 89.2% en el punto marcado a los 5.011 segundos.
- **Optimización Post-Implementación:** La CPU ahora trabaja a un nivel significativamente más bajo, cerca del 50%, gracias a la reutilización de datos cacheados y la optimización en el procesamiento de imágenes.

![Uso de CPU - Detalle Collector](image-url)

### Análisis de la Aplicación usando Firebase Test Lab

#### Resumen de Resultados de la Prueba
- **Nombre de la Prueba:** Prueba Robo
- **Fecha y Hora:** 12/5/24, 5:23 p.m.
- **Resultado General:** Correcta
- **Errores:** 0
- **Pruebas Correctas:** 9
- **Total de Dispositivos:** 9

#### Detalles de los Dispositivos
- **Galaxy Note9:** Nivel de API 29, Configuración Regional: Inglés (Estados Unidos)
- **Galaxy Z Fold4:** Nivel de API 33, Configuración Regional: Inglés (Estados Unidos)
- **AQUOS sense2 SH-01L:** Nivel de API 28, Configuración Regional: Inglés (Estados Unidos)
- **Galaxy Tab A (2016):** Nivel de API 27, Configuración Regional: Inglés (Estados Unidos)
- **F-01L:** Nivel de API 27, Configuración Regional: Inglés (Estados Unidos)
- **Pixel 5:** Nivel de API 30, Configuración Regional: Inglés (Estados Unidos)
- **Pixel 7:** Nivel de API 33, Configuración Regional: Inglés (Estados Unidos)
- **Nokia 1:** Nivel de API 27, Configuración Regional: Inglés (Estados Unidos)
- **Galaxy A03s:** Nivel de API 33, Configuración Regional: Inglés (Estados Unidos)

#### Pruebas sobre API 27
- **Dispositivos probados con API 27:**
  - **Galaxy Tab A (2016):** Configuración Regional: Inglés (Estados Unidos), Duración de Rastreo: 1 min 12 s, Acciones Realizadas: 36, Actividades Exploradas: 2, Pantallas Exploradas: 8
  - **F-01L**
  - **Nokia 1**

![Resultados de las Pruebas de Firebase Test Lab sobre API 27](image-url)

#### Pruebas sobre API 28
- **Dispositivos probados con API 28:**
  - **AQUOS sense2 SH-01L:** Configuración Regional: Inglés (Estados Unidos), Duración de Rastreo: 1 min 32 s, Acciones Realizadas: 42, Actividades Exploradas: 3, Pantallas Exploradas: 11

![Resultados de las Pruebas de Firebase Test Lab sobre API 28](image-url)

#### Pruebas sobre API 33
- **Dispositivos probados con API 33:**
  - **Galaxy Z Fold4:** Configuración Regional: Inglés (Estados Unidos), Duración de Rastreo: 1 min 5 s, Acciones Realizadas: 63, Actividades Exploradas: 4, Pantallas Exploradas: 15

![Resultados de las Pruebas de Firebase Test Lab sobre API 33](image-url)

## Accesibilidad

### Pruebas de Accesibilidad con Firebase
Para mejorar la accesibilidad de la aplicación, realizamos pruebas exhaustivas utilizando Firebase Test Lab y otras herramientas específicas.

#### Herramientas Utilizadas
- **TalkBack:** Utilizamos TalkBack, la herramienta nativa de Android, para evaluar cómo los usuarios con discapacidades visuales interactúan con la aplicación.
- **Accessibility Scanner:** Instalamos y ejecutamos Accessibility Scanner para identificar oportunidades de mejora en la accesibilidad de la aplicación.
- **Pruebas Automatizadas de Accesibilidad:** Implementamos pruebas automatizadas usando la librería Accessibility Testing Framework for Android para validar los cambios de accesibilidad de manera continua.
- **Firebase Test Lab:** Utilizamos Firebase Test Lab para realizar pruebas de accesibilidad en diferentes dispositivos y escenarios, asegurando una cobertura amplia y detallada.

#### Resultados
- **TalkBack:** La navegación y la descripción del contenido mediante TalkBack fueron fluidas y precisas, mejorando significativamente la experiencia para usuarios con discapacidades visuales.
- **Accessibility Scanner:** Identificamos y corregimos varias oportunidades de mejora, como la falta de descripciones de contenido en algunos elementos y problemas menores de contraste de colores.
- **Pruebas Automatizadas:** Las pruebas automatizadas validaron consistentemente las mejoras de accesibilidad implementadas, asegurando que la aplicación cumpliera con los estándares de accesibilidad en cada iteración de desarrollo.
- **Firebase Test Lab:** Las pruebas en Firebase Test Lab aseguraron una cobertura amplia en diferentes dispositivos y escenarios, identificando y corrigiendo problemas específicos de accesibilidad en diversos contextos de uso.

### Pruebas de Reconocimiento
Además de las pruebas mencionadas, se llevaron a cabo pruebas de reconocimiento para asegurar que la aplicación cumpla con los estándares de accesibilidad y sea fácil de usar para todos los usuarios.

#### Tipos de Pruebas Realizadas
1. **Pruebas de Lectores de Pantalla:**
   - **Descripción de Contenido:** Verificamos que todos los elementos de la interfaz de usuario tuvieran descripciones de contenido adecuadas utilizando el atributo `android:contentDescription`.
   - **Navegación Táctil:** Aseguramos que la navegación táctil fuera coherente y que todos los componentes interactivos fueran fácilmente localizables y usables mediante TalkBack.

2. **Pruebas de Texto a Voz y Voz a Texto:**
   - **Implementación de Text to Speech (TTS):** Probamos la funcionalidad TTS en varias secciones de la aplicación para garantizar que el contenido textual pudiera ser leído en voz alta correctamente.
   - **Reconocimiento de Voz:** Verificamos que los comandos de voz y la conversión de voz a texto funcionaran de manera eficiente, permitiendo a los usuarios interactuar con la aplicación sin necesidad de utilizar el teclado.

3. **Pruebas de Contraste de Colores:**
   - **Evaluación de Contraste:** Revisamos todos los elementos visuales para asegurarnos de que los colores cumplieran con los estándares de contraste recomendados para usuarios con daltonismo y otras deficiencias visuales.

4. **Pruebas de Tamaño de Interfaz:**
   - **Tamaño Mínimo de Componentes:** Verificamos que todos los componentes interactivos tuvieran un tamaño mínimo de 48 dp por 48 dp, según las recomendaciones para la exploración táctil.

## Conclusiones

- **Reducción del Uso de CPU mediante Caché:** La implementación de un mecanismo de caché para manejar las cargas de datos masivas resultó en una reducción significativa del uso de la CPU. Anteriormente, los picos de CPU alcanzaban casi el 80% durante las operaciones intensivas, mientras que después de la implementación, la CPU se estabilizó alrededor del 50%, mejorando la eficiencia del procesamiento de datos.
- **Mejora en la Fluidez de la Interfaz de Usuario:** La utilización de técnicas de caché y optimización de hilos resultó en una notable disminución de los marcos inestables (janky frames). Esto sugiere que la experiencia de usuario ha mejorado significativamente, con una interfaz más fluida y tiempos de respuesta más rápidos, especialmente durante la navegación y el scroll en listas de gran tamaño.
- **Optimización de la Gestión de Memoria:** La optimización de la gestión de memoria, particularmente mediante el uso de librerías como Glide para la carga de imágenes, permitió una reducción en el uso de memoria. Esto se traduce en una disminución del riesgo de errores de memoria insuficiente (Out of Memory) y un mejor rendimiento general de la aplicación.
- **Reducción de Errores ANR:** La implementación de co-rutinas y la optimización de la gestión de hilos han sido críticas para reducir los errores "Application Not Responding" (ANR). Al mover tareas intensivas fuera del hilo principal, se ha mejorado la capacidad de respuesta de la aplicación, reduciendo significativamente los ANR.
- **Estabilidad del Uso de Recursos de Red:** Las pruebas de rendimiento mostraron que la frecuencia de red recibida y enviada se ha estabilizado, con picos controlados en momentos clave. Esto indica una mejor gestión de las operaciones de red, lo que puede contribuir a una experiencia de usuario más suave y eficiente.
- **Eficiencia en la Carga de Datos:** La utilización de Room para el almacenamiento local ha mejorado la eficiencia en la carga de datos, reduciendo la dependencia de llamadas constantes a la API. Esto no solo mejora el rendimiento, sino que también reduce la carga en el servidor backend, contribuyendo a una mayor escalabilidad.
- **Consistencia en Diferentes Configuraciones de Dispositivos:** Las pruebas realizadas en diversos dispositivos y niveles de API (27 a 33) mostraron que la aplicación mantiene un rendimiento consistente. Esto demuestra la robustez de las optimizaciones implementadas, garantizando un buen funcionamiento en una amplia gama de dispositivos y versiones de Android.
- **Impacto Positivo de Firebase Test Lab:** El uso de Firebase Test Lab para pruebas remotas permitió identificar y corregir problemas específicos en dispositivos reales, mejorando la cobertura de pruebas y asegurando que la aplicación funcione de manera óptima en diferentes entornos de usuario.
- **Mejora en el Tiempo de Respuesta de la UI:** Las optimizaciones en la carga y procesamiento de datos han resultado en una notable mejora en el tiempo de respuesta de la interfaz de usuario. Esto es particularmente evidente en actividades que anteriormente mostraban retrasos significativos debido a la carga intensiva de datos.
- **Adopción de Mejores Prácticas en Ingeniería de Software:** El informe destaca la importancia de adoptar mejores prácticas en ingeniería de software, como la implementación de co-rutinas, caché eficiente y el uso de herramientas de profiling. Estas prácticas no solo mejoran el rendimiento, sino que también aseguran una mayor sostenibilidad y escalabilidad de la aplicación a largo plazo.

## Referencias
1. [Tutorial de Profiling](https://thesoftwaredesignlab.github.io/SE4MACodelabs/android-profiling/index.html#0)
2. [Pruebas con Firebase](https://thesoftwaredesignlab.github.io/SE4MACodelabs/monkey-rip-tests/index.html#0)
3. [Glide](https://bumptech.github.io/glide/)
4. [Room](https://developer.android.com/training/data-storage/room)
