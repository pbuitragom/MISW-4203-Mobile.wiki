# Sprint 2 - Iteración 2 - Actualizaciones y Micro optimizaciones de la Aplicación Móvil "Vinilos"

El segundo sprint para la aplicación Vinilos se centró en la integración de funcionalidades críticas para el usuario, optimizando la gestión de artistas y la navegación de la aplicación. La implementación se realizó siguiendo las mejores prácticas de ingeniería de software.

## Objetivos del Sprint
### Historia de Usuario 03
**Consultar el listado de artistas**: Desarrollar una vista que permita listar todos los artistas de forma eficiente, utilizando almacenamiento en caché para reducir el consumo de recursos.

### Historia de Usuario 04
**Consultar la información detallada de un artista**: Mostrar información completa sobre el artista seleccionado desde la lista, incluyendo su biografía y discografía.

### Historia de Usuario 07
**Gestionar Menú**: Asegurar que el menú de la aplicación permita una navegación fluida entre diferentes secciones.

## Implementaciones
### Estructura MVVM
La aplicación sigue el patrón Model-View-ViewModel (MVVM), que facilita la separación de responsabilidades y mejora la mantenibilidad.

### Manejo de Hilos y Co-rutinas
Se utilizaron co-rutinas de Kotlin para evitar errores de "Application Not Responding" (ANR) al delegar operaciones en hilos separados para entrada/salida y la actualización de la interfaz.

### Gestión de Menú
El menú se gestiona a través de `VinilosActivityBase`, que permite compartir la lógica común entre actividades, garantizando un acceso coherente a `AlbumActivity` y `PerformerActivity`.

### Gestión de Artistas
El listado y detalle de artistas se realiza con `PerformerViewAdapter`, `PerformerListener` y `PerformerViewModel`, ofreciendo un `RecyclerView` fluido para navegar y seleccionar artistas.

## Microoptimizaciones y Análisis de Desempeño
### Microoptimizaciones
Se implementaron las siguientes microoptimizaciones siguiendo [este tutorial](https://thesoftwaredesignlab.github.io/SE4MACodelabs/android-microoptimizations/index.html#0):
- **Optimización de Almacenamiento**: Uso de estructuras de caché para reducir llamadas innecesarias a la red.
- **Mejora en el Desplazamiento**: Implementación de `ViewHolder` en `RecyclerView` para evitar la recreación de vistas y reducir la latencia.
- **Gestión de Memoria**: Uso de bibliotecas ligeras como Glide para cargar imágenes de forma eficiente.

### Análisis de Desempeño
Para identificar y abordar problemas de rendimiento se utilizó [este tutorial](https://thesoftwaredesignlab.github.io/SE4MACodelabs/android-profiling/index.html#0):
- **Perfilamiento de Flujo de Datos**: Usando herramientas de perfilamiento se identificaron cuellos de botella en el acceso a la base de datos.
- **Pruebas de Carga**: Las pruebas con escenarios de carga elevada permitieron ajustar las consultas a la base de datos y optimizar los tiempos de respuesta.

## Resultados Obtenidos
- **HU03**: El listado de artistas es eficiente y usa almacenamiento en caché para un desplazamiento rápido.
- **HU04**: La vista detallada de artistas está bien estructurada gracias a un `PerformerViewModel` que separa los datos de la interfaz.
- **HU07**: El menú permite una navegación fluida, coherente y accesible entre secciones.

El Sprint 2 resultó en una aplicación Vinilos sólida y funcional. Las microoptimizaciones y el análisis de desempeño mejoraron la eficiencia de la aplicación. La implementación de patrones como MVVM y co-rutinas permitió un desarrollo limpio y robusto. Los logros de este sprint sientan una base sólida para futuras iteraciones.

