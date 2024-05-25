# Sprint 3 Review

Durante el Sprint 3, nuestro equipo de desarrollo ha trabajado diligentemente para implementar una serie de historias de usuarios críticas para la funcionalidad y experiencia del usuario en nuestra aplicación móvil Vinilos. A continuación, se detalla el progreso y las implementaciones realizadas en este sprint.


## Objetivos del Sprint 3

Los objetivos del Sprint 3 se centraron en la implementación de las siguientes historias de usuario:
- HU05: Consultar listado de coleccionistas.
- HU06: Consultar la información detallada de coleccionista.
- HU08: Crear coleccionista.

Estas funcionalidades mejoran significativamente la capacidad de los usuarios para interactuar con la base de datos de coleccionistas y añaden valor al ecosistema de la aplicación.

## Historias de Usuario Implementadas

### Iteración 1 - Sprint 1

### [**HU01**](https://github.com/pbuitragom/MISW-4203-Mobile/wiki/HU01): Consultar catálogo de álbumes

**Descripción:** Como usuario, quiero ver una lista de álbumes para explorar música nueva.

**Implementación:**

- **Modelo:** Se creó el modelo `Album` que incluye propiedades como `albumId`, `name`, `cover`, `releaseDate`, `description`, `genre`, y `recordLabel`.
- **Repositorio:** Se implementaron `AlbumRepository` y `AlbumRepositoryImpl` para gestionar la obtención de datos de álbumes desde la API externa.
- **Servicio Adaptador:** `AlbumServiceAdapter` se utilizó para realizar solicitudes HTTP a la API externa, recuperando datos de álbumes.
- **Vista:** Se desarrolló `AlbumActivity` que incluye un `RecyclerView` para mostrar la lista de álbumes y un `SearchView` para filtrar álbumes.
- **Adapter:** `AlbumViewAdapter` gestiona la visualización de cada álbum en la lista, incluyendo la funcionalidad de filtrado.
- **ViewModel:** `AlbumViewModel` gestiona la lógica de negocio y la comunicación entre la vista y el repositorio.

### [**HU02**](https://github.com/pbuitragom/MISW-4203-Mobile/wiki/HU02): Consultar la información detallada de un álbum

**Descripción:** Como usuario, quiero ver los detalles de un álbum específico para conocer más sobre él.

**Implementación:**

- **Modelo:** `Album` ya se había definido con todas las propiedades necesarias.
- **Vista:** Se creó `AlbumDetailActivity` que muestra los detalles completos del álbum, utilizando `Glide` para cargar imágenes.
- **ViewModel:** `AlbumViewModel` maneja la carga y observación de los datos de un álbum específico.

### Iteración 2 - Sprint 2

### [**HU03**](https://github.com/pbuitragom/MISW-4203-Mobile/wiki/HU03): Consultar el listado de artistas

**Descripción:** Como usuario, quiero ver una lista de intérpretes para descubrir nuevos artistas.

**Implementación:**

- **Modelo:** Se creó el modelo `Performer` con propiedades como `id`, `name`, `image`, `description`, y `birthDate`.
- **Repositorio:** Se implementaron `PerformerRepository` y `PerformerRepositoryImpl` para gestionar la obtención de datos de intérpretes desde la API externa.
- **Servicio Adaptador:** `PerformerServiceAdapter` se utilizó para realizar solicitudes HTTP a la API externa, recuperando datos de intérpretes.
- **Vista:** Se desarrolló `PerformerActivity` que incluye un `RecyclerView` para mostrar la lista de intérpretes y un `SearchView` para filtrar intérpretes.
- **Adapter:** `PerformerViewAdapter` gestiona la visualización de cada intérprete en la lista, incluyendo la funcionalidad de filtrado.
- **ViewModel:** `PerformerViewModel` gestiona la lógica de negocio y la comunicación entre la vista y el repositorio.

### [**HU04**](https://github.com/pbuitragom/MISW-4203-Mobile/wiki/HU04): Consultar la información detallada de un artista

**Descripción:** Como usuario, quiero ver los detalles de un intérprete específico para conocer más sobre él.

**Implementación:**

- **Modelo:** `Performer` ya se había definido con todas las propiedades necesarias.
- **Vista:** Se creó `PerformerDetailActivity` que muestra los detalles completos del intérprete, utilizando `Glide` para cargar imágenes.
- **ViewModel:** `PerformerViewModel` maneja la carga y observación de los datos de un intérprete específico.

### [**HU07**](https://github.com/pbuitragom/MISW-4203-Mobile/wiki/HU07): Gestionar Menú

**Descripción:** Como usuario, quiero un menú de navegación intuitivo para acceder fácilmente a las diferentes secciones de la aplicación.

**Implementación:**

- **Vista:** Se implementó un menú de navegación accesible desde cada `Activity`, permitiendo a los usuarios moverse entre las secciones de Álbumes, Intérpretes y Coleccionistas.
- **Componentes:** Se utilizaron `BottomNavigationView` y `NavigationView` para proporcionar un menú de navegación intuitivo y consistente en toda la aplicación.
- **Integración:** Cada `Activity` se ajustó para incluir y manejar el menú de navegación, asegurando una experiencia de usuario fluida y coherente.

## Iteración 3 - Sprint 3

### [**HU05**](https://github.com/pbuitragom/MISW-4203-Mobile/wiki/HU05): Consultar listado de coleccionistas

**Descripción:** Como usuario, quiero ver una lista de coleccionistas para saber quiénes son.

**Implementación:**

- **Modelo:** Se creó el modelo `Collector` con propiedades como `id`, `name`, `telephone`, y `email`.
- **Repositorio:** Se implementaron `CollectorRepository` y `CollectorRepositoryImpl` para gestionar la obtención de datos de coleccionistas desde la API externa.
- **Servicio Adaptador:** `CollectorServiceAdapter` se utilizó para realizar solicitudes HTTP a la API externa, recuperando datos de coleccionistas.
- **Vista:** Se desarrolló `CollectorActivity` que incluye un `RecyclerView` para mostrar la lista de coleccionistas y un `SearchView` para filtrar coleccionistas.
- **Adapter:** `CollectorViewAdapter` gestiona la visualización de cada coleccionista en la lista, incluyendo la funcionalidad de filtrado.
- **ViewModel:** `CollectorViewModel` gestiona la lógica de negocio y la comunicación entre la vista y el repositorio.

### [**HU06**](https://github.com/pbuitragom/MISW-4203-Mobile/wiki/HU06): Consultar la información detallada de coleccionista

**Descripción:** Como usuario, quiero ver los detalles de un coleccionista específico para conocer más sobre él.

**Implementación:**

- **Modelo:** `Collector` ya se había definido con todas las propiedades necesarias.
- **Vista:** Se creó `CollectorDetailActivity` que muestra los detalles completos del coleccionista.
- **ViewModel:** `CollectorViewModel` maneja la carga y observación de los datos de un coleccionista específico.

### [**HU08**](https://github.com/pbuitragom/MISW-4203-Mobile/wiki/HU08): Crear Coleccionista

**Descripción:** Como administrador, quiero crear nuevos coleccionistas para mantener actualizada la base de datos.

**Implementación:**

- **Vista:** Se desarrolló `CreateCollectorActivity` para permitir la creación de nuevos coleccionistas mediante un formulario.
- **ViewModel:** `CollectorViewModel` maneja la lógica de negocio para la creación de nuevos coleccionistas y la comunicación con el repositorio.
- **Repositorio:** `CollectorRepositoryImpl` incluye el método `save` para almacenar nuevos coleccionistas en la base de datos a través de la API externa.
- **Servicio Adaptador:** `CollectorServiceAdapter` se utiliza para realizar solicitudes POST a la API externa para guardar nuevos coleccionistas.


## Sustentación de las 8 Historias de Usuarios Implementadas 

* [**Sustencación 8 Historias Implementadas**](https://uniandes-my.sharepoint.com/:v:/g/personal/p_buitragom_uniandes_edu_co/Ec_nILzY_a9Hm1EX6Sova-EBq0WDFNlwNrHbI0JmgqYZsQ?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=aGJUdJ)

## Informe de Microoptimizaciones y Análisis de Desempeño

Para mantener el rendimiento de la aplicación y mejorar la experiencia del usuario, hemos implementado varias estrategias de optimización y realizado un análisis de desempeño exhaustivo.

### Estrategias de Caché

Utilizamos almacenamiento local para reducir las llamadas a la red. Implementamos caché para los datos de los álbumes, intérpretes y coleccionistas, mejorando significativamente la velocidad de carga y la experiencia del usuario.

### Uso de Glide y Picasso

Para cargar imágenes de manera eficiente, integramos las bibliotecas Glide y Picasso. Estas herramientas nos permiten manejar la carga y visualización de imágenes de manera optimizada, reduciendo el consumo de memoria y mejorando la fluidez de la aplicación.

### Patrón ViewHolder

Implementamos el patrón ViewHolder en nuestros adapters de RecyclerView. Esto minimiza la creación de vistas durante el desplazamiento, mejorando el rendimiento y reduciendo la latencia en la interfaz de usuario.

### Profiling

Realizamos un perfilado exhaustivo de la aplicación. Identificamos problemas como consultas ineficientes en la base de datos y procesos que bloqueaban el hilo principal. Estos problemas fueron corregidos para mejorar el rendimiento general de la aplicación.

* [**Reporte de Profiling**](https://github.com/pbuitragom/MISW-4203-Mobile/wiki/Informe-Final-de-An%C3%A1lisis-de-Desempe%C3%B1o-%E2%80%90-Sprint-3-%E2%80%90-Iteraci%C3%B3n-3-en-%22Vinilos%22)

### Manejo de Hilos y Corrutinas

Para evitar errores ANR, implementamos las siguientes técnicas:

- **Co-rutinas de Kotlin:** Delegamos procesos pesados al hilo IO utilizando `Dispatchers.IO`, asegurando que las operaciones intensivas no bloqueen el hilo principal.
- **Estrategias de Caching:** Implementamos estructuras de caché para evitar llamadas duplicadas a la red, agilizando el rendimiento de las vistas.

* [**Reporte del Uso de Hilos Co‐rutinas**](https://github.com/pbuitragom/MISW-4203-Mobile/wiki/Reporte-del-Uso-de-Hilos-Co%E2%80%90rutinas-para-Evitar-%E2%80%9CApplication-Not-Responding-Errors%E2%80%9D-(ANRs)-en-%22Vinilos%22-Sprint-3-%E2%80%90-Iteraci%C3%B3n-3)

### Pruebas de Desempeño y Reconocimiento 

Realizamos pruebas de desempeño utilizando las siguientes herramientas:

- **Firebase Test Lab:** Evaluamos la estabilidad de la aplicación en diferentes dispositivos, asegurando una experiencia de usuario consistente y sin fallos. Realizamos pruebas de reconocimiento automatizadas para identificar y corregir posibles fallos en la interfaz de usuario y la lógica de la aplicación.
* [**Reporte de Análisis de Desempeño**](https://github.com/pbuitragom/MISW-4203-Mobile/wiki/Informe-Final-de-An%C3%A1lisis-de-Desempe%C3%B1o-%E2%80%90-Sprint-3-%E2%80%90-Iteraci%C3%B3n-3-en-%22Vinilos%22)

### Reporte de Accesibilidad con Firebase

Utilizamos Firebase para generar un reporte de accesibilidad, identificando áreas de mejora en la accesibilidad de la aplicación. Implementamos correcciones basadas en este reporte para asegurar que nuestra aplicación sea accesible para todos los usuarios.
* [**Reporte de Accesibilidad**](https://github.com/pbuitragom/MISW-4203-Mobile/wiki/Reporte-de-Accesibilidad-en-%22Vinilos%22-Sprint-3-%E2%80%90-Iteraci%C3%B3n-3)

## Evidencias de Pruebas Espresso:
* [**Código Script/Casos de Pruebas**](https://github.com/pbuitragom/MISW-4203-Mobile/tree/main/app/src/androidTest/java/co/com/uniandes/vinilos/collector/view)
* [**Video de Ejecución de Pruebas E2E**](https://www.loom.com/share/f266c8968f8c4838b94c04a1c5507560?sid=155d4baf-e7c6-4345-b220-b74806d67085)

## Resultados Obtenidos

El Sprint 3 ha sido exitoso en la implementación de las historias de usuarios planificadas y en la optimización del rendimiento de la aplicación. Las funcionalidades añadidas y las mejoras de rendimiento proporcionan una experiencia de usuario fluida y eficiente.

   * [**Archivo APK listo para instalar**](https://github.com/pbuitragom/MISW-4203-Mobile/releases/download/v0.0.3/vinyls.zip)
   * [**Release Sprint 3**](https://github.com/pbuitragom/MISW-4203-Mobile/releases/tag/v0.0.3)
   * [**Código de la app con las historias de usuario de la iteración 3 - Sprint 3**](https://github.com/pbuitragom/MISW-4203-Mobile/tree/main)  
   * [**Video - Demostración Sprint 3**](https://uniandes-my.sharepoint.com/:v:/g/personal/p_buitragom_uniandes_edu_co/Ec_nILzY_a9Hm1EX6Sova-EBq0WDFNlwNrHbI0JmgqYZsQ?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=z0c6Bm)

## Conclusiones del Sprint 3

En resumen, el Sprint 3 ha sido un éxito en términos de implementación y optimización. Hemos logrado cumplir con los objetivos establecidos, mejorando significativamente la experiencia del usuario y la eficiencia de nuestra aplicación.


