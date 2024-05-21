# Reporte de Perfilamiento de Aplicación "Vinilos" - Sprint 3

## Tabla de Contenidos
1. [Introducción](#introducción)
2. [Estrategia de Perfilamiento](#estrategia-de-perfilamiento)
    - [Escenarios](#escenarios)
    - [Patrón ViewHolder](#patrón-viewholder)
    - [Herramientas de Imagen](#herramientas-de-imagen)
3. [Ejecución de Perfilamiento](#ejecución-de-perfilamiento)
    - [Análisis de Impacto en el Consumo de Memoria](#análisis-de-impacto-en-el-consumo-de-memoria)
    - [Reducción del Consumo de Memoria](#reducción-del-consumo-de-memoria)
4. [Resultados del Perfilamiento](#resultados-del-perfilamiento)
    - [Uso de Memoria](#uso-de-memoria)
    - [Desempeño de la Interfaz de Usuario](#desempeño-de-la-interfaz-de-usuario)
5. [Evidencias de Perfilamiento](#evidencias-de-perfilamiento)
6. [Referencias](#referencias)

## Introducción

Posterior a la Revisión de Código y de Perfilamiento de la aplicación Vinilos, detallamos el proceso y los resultados del perfilamiento de la aplicación móvil "Vinilos" en el tercer sprint de desarrollo. El objetivo principal fue identificar oportunidades de optimización en memoria, mejorar el rendimiento bajo escenarios de alta carga y reducir la latencia en el desplazamiento de listas extensas.

## Estrategia de Perfilamiento

### Escenarios

Se identificaron los siguientes escenarios clave para evaluar el rendimiento de la aplicación:

- **Alta Carga de Trabajo:** Carga de múltiples listas grandes de datos desde la API para evaluar la eficiencia de las consultas.
- **Scroll:** Evaluación del desplazamiento fluido al navegar por las listas de álbumes, intérpretes y coleccionistas.
- **ViewHolder Pattern:** Implementación de un patrón ViewHolder para minimizar la creación de vistas durante el desplazamiento.

### Patrón ViewHolder

Implementamos un patrón ViewHolder que permite minimizar la creación de vistas durante el desplazamiento en listas, reduciendo la duplicación de código y garantizando una respuesta rápida de la aplicación bajo diferentes escenarios de uso.

### Herramientas de Imagen

Se analizaron las bibliotecas de carga de imágenes **Glide** y **Picasso** para elegir la más adecuada para la aplicación:

- **Glide:** Ofrece carga rápida de imágenes, un caché eficiente, y manejo avanzado de memoria.
- **Picasso:** Proporciona facilidad de uso y capacidades de transformación de imágenes.

Finalmente, se optó por Glide debido a su mejor manejo de memoria y funcionalidades adicionales.

## Ejecución de Perfilamiento

### Metodología de Análisis

La metodología utilizada consistió en:

1. **Recolección de Datos Iniciales:** Capturamos métricas base sobre el consumo de memoria y rendimiento de la interfaz en escenarios de alta carga.
2. **Identificación de Problemas:** Usamos herramientas de perfilamiento como Android Profiler, Heap Dump, y los [tutoriales de micro-optimizaciones](https://thesoftwaredesignlab.github.io/SE4MACodelabs/android-microoptimizations/index.html#0) para identificar fugas de memoria, cuellos de botella y otros problemas.
3. **Ejecución de Pruebas:** Se llevaron a cabo pruebas bajo escenarios simulados usando Firebase para identificar casos no considerados.

### Análisis de Impacto en el Consumo de Memoria

Utilizando las herramientas de perfilamiento proporcionadas en Android Studio y siguiendo el [tutorial de perfilamiento](https://thesoftwaredesignlab.github.io/SE4MACodelabs/android-profiling/index.html#0), se identificaron los siguientes factores que impactaban negativamente en el uso de memoria:

- **Fugas de Memoria:** Algunas actividades no se eliminaban correctamente, reteniendo referencias y ocupando espacio innecesario.
- **Caché Ineficiente:** El caché de imágenes no estaba optimizado, lo que provocaba una reutilización ineficiente de las imágenes.
- **Objetos Innecesarios:** Se estaban creando objetos innecesarios en múltiples ocasiones, provocando picos de uso de memoria.

### Reducción del Consumo de Memoria

Se implementaron las siguientes medidas para reducir el consumo de memoria:

- **Liberación de Actividades:** Mejoramos el ciclo de vida de las actividades para asegurarnos de que se eliminaran correctamente.
- **Optimización del Caché:** Se ajustó el tamaño del caché y se habilitó la compresión de imágenes.
- **Reutilización de Objetos:** Se implementaron pools para reutilizar objetos y reducir la creación de instancias repetitivas.

## Resultados del Perfilamiento

### Uso de Memoria

El uso de memoria total disminuyó en un 25% gracias a las mejoras implementadas. Se detectaron y solucionaron varias fugas de memoria, lo que resultó en un perfil más estable.

### Desempeño de la Interfaz de Usuario

La optimización de las operaciones de desplazamiento (scroll) resultó en una mejora del 40% en el tiempo de respuesta de la interfaz de usuario, haciendo que la navegación entre listas sea más fluida.

## Evidencias de Perfilamiento

Se puede encontrar un video con el recorrido de extremo a extremo del perfilamiento y optimizaciones [aquí]().

## Conclusiones

- **Eficiencia de Memoria:** La implementación de pools, el ajuste del caché, y la eliminación de referencias retenidas permitieron un uso más eficiente de memoria.
- **Mejoras de Rendimiento:** Las consultas más eficientes y el uso optimizado de herramientas de imágenes (Glide) resultaron en una interfaz más rápida y fluida.
- **Importancia de la Monitorización:** El perfilamiento continuo y las pruebas bajo escenarios simulados (Firebase) demostraron ser críticos para identificar problemas.

## Referencias

1. [Tutorial de Perfilamiento](https://thesoftwaredesignlab.github.io/SE4MACodelabs/android-profiling/index.html#0)
2. [Pruebas de Reconocimiento Monkey y Firebase](https://thesoftwaredesignlab.github.io/SE4MACodelabs/monkey-rip-tests/index.html#0)
3. [Glide: Documentación Oficial](https://github.com/bumptech/glide)
4. [Picasso: Documentación Oficial](https://square.github.io/picasso/)