# Sprint 3 - Iteración 3 - MVP - Performance y Micro optimizaciones, Mejoras de Accesibilidad de la Aplicación Móvil "Vinilos"


## Objetivos del Sprint 3

En el Sprint 3, nuestro equipo de desarrollo se centrará en la implementación de tres historias de usuario críticas para mejorar la funcionalidad y la experiencia del usuario en la aplicación móvil Vinilos. Los objetivos específicos de este sprint son:

1. **Consultar listado de coleccionistas [(HU05)](https://github.com/pbuitragom/MISW-4203-Mobile/wiki/HU05)**
   - Como usuario, quiero ver una lista de coleccionistas para saber quiénes son.

2. **Consultar la información detallada de coleccionista [(HU06)](https://github.com/pbuitragom/MISW-4203-Mobile/wiki/HU06)**
   - Como usuario, quiero ver los detalles de un coleccionista específico para conocer más sobre él.

3. **Crear coleccionista [(HU08)](https://github.com/pbuitragom/MISW-4203-Mobile/wiki/HU08)**
   - Como administrador, quiero crear nuevos coleccionistas para mantener actualizada la base de datos.

## Descripción de las Tareas

### [HU05](https://github.com/pbuitragom/MISW-4203-Mobile/wiki/HU05): Consultar listado de coleccionistas

**Implementación:**

- **Modelo:** Crear el modelo `Collector` con propiedades como `id`, `name`, `telephone`, y `email`.
- **Repositorio:** Implementar `CollectorRepository` y `CollectorRepositoryImpl` para gestionar la obtención de datos de coleccionistas desde la API externa.
- **Servicio Adaptador:** Utilizar `CollectorServiceAdapter` para realizar solicitudes HTTP a la API externa y recuperar datos de coleccionistas.
- **Vista:** Desarrollar `CollectorActivity` que incluya un `RecyclerView` para mostrar la lista de coleccionistas y un `SearchView` para filtrar coleccionistas.
- **Adapter:** Implementar `CollectorViewAdapter` para gestionar la visualización de cada coleccionista en la lista, incluyendo la funcionalidad de filtrado.
- **ViewModel:** Gestionar la lógica de negocio y la comunicación entre la vista y el repositorio mediante `CollectorViewModel`.

### [HU06](https://github.com/pbuitragom/MISW-4203-Mobile/wiki/HU06): Consultar la información detallada de coleccionista

**Implementación:**

- **Modelo:** Utilizar el modelo `Collector` ya definido con las propiedades necesarias.
- **Vista:** Crear `CollectorDetailActivity` que muestre los detalles completos del coleccionista.
- **ViewModel:** Manejar la carga y observación de los datos de un coleccionista específico mediante `CollectorViewModel`.

### [HU08](https://github.com/pbuitragom/MISW-4203-Mobile/wiki/HU08): Crear coleccionista

**Implementación:**

- **Vista:** Desarrollar `CreateCollectorActivity` para permitir la creación de nuevos coleccionistas mediante un formulario.
- **ViewModel:** Gestionar la lógica de negocio para la creación de nuevos coleccionistas y la comunicación con el repositorio mediante `CollectorViewModel`.
- **Repositorio:** Implementar el método `save` en `CollectorRepositoryImpl` para almacenar nuevos coleccionistas en la base de datos a través de la API externa.
- **Servicio Adaptador:** Utilizar `CollectorServiceAdapter` para realizar solicitudes POST a la API externa y guardar nuevos coleccionistas.

## Estrategias de Optimización y Pruebas de Desempeño

Para mantener el rendimiento de la aplicación y mejorar la experiencia del usuario, implementaremos las siguientes estrategias de optimización y realizaremos pruebas de desempeño exhaustivas:

### Estrategias de Caché

- **Almacenamiento Local:** Reducir las llamadas a la red mediante el uso de almacenamiento local, siguiendo [este tutorial](https://developer.android.com/topic/performance/cache).

### Herramientas de Carga de Imágenes

- **Glide y Picasso:** Utilizar estas herramientas para cargar imágenes de manera eficiente, reduciendo el consumo de memoria y mejorando la fluidez de la aplicación.

### Patrón ViewHolder

- **RecyclerView Adapter:** Implementar el patrón ViewHolder para minimizar la creación de vistas durante el desplazamiento, mejorando el rendimiento de la interfaz de usuario.

### Profiling

- **Análisis de Desempeño:** Realizar un perfilado exhaustivo de la aplicación siguiendo [este tutorial](https://developer.android.com/studio/profile) para identificar y corregir problemas de desempeño.

* [**Reporte de Profiling**](https://github.com/pbuitragom/MISW-4203-Mobile/wiki/Informe-Final-de-An%C3%A1lisis-de-Desempe%C3%B1o-%E2%80%90-Sprint-3-%E2%80%90-Iteraci%C3%B3n-3-en-%22Vinilos%22)

### Manejo de Hilos y Corrutinas

- **Co-rutinas de Kotlin:** Delegar procesos pesados al hilo IO utilizando `Dispatchers.IO` para evitar errores ANR.
- **Estrategias de Caching:** Implementar estructuras de caché para evitar llamadas duplicadas a la red, agilizando el rendimiento de las vistas.

* [**Reporte del Uso de Hilos Co‐rutinas**](https://github.com/pbuitragom/MISW-4203-Mobile/wiki/Reporte-del-Uso-de-Hilos-Co%E2%80%90rutinas-para-Evitar-%E2%80%9CApplication-Not-Responding-Errors%E2%80%9D-(ANRs)-en-%22Vinilos%22-Sprint-3-%E2%80%90-Iteraci%C3%B3n-3)

### Pruebas de Desempeño y Reconocimiento 

- **Firebase Test Lab:** Evaluar la estabilidad de la aplicación en diferentes dispositivos. Adicionalmente, realizar pruebas de reconocimiento automatizadas para identificar y corregir posibles fallos en la interfaz de usuario y la lógica de la aplicación.

* [**Reporte de Análisis de Desempeño**](https://github.com/pbuitragom/MISW-4203-Mobile/wiki/Informe-Final-de-An%C3%A1lisis-de-Desempe%C3%B1o-%E2%80%90-Sprint-3-%E2%80%90-Iteraci%C3%B3n-3-en-%22Vinilos%22)

### Accesibilidad con Firebase

- **Accesibilidad:** Utilizar Firebase para generar un reporte de accesibilidad e implementar correcciones para asegurar que la aplicación sea accesible para todos los usuarios.

* [**Reporte de Accesibilidad**](https://github.com/pbuitragom/MISW-4203-Mobile/wiki/Reporte-de-Accesibilidad-en-%22Vinilos%22-Sprint-3-%E2%80%90-Iteraci%C3%B3n-3)

## Pruebas Espresso:
* [**Código Script/Casos de Pruebas**](https://github.com/pbuitragom/MISW-4203-Mobile/tree/main/app/src/androidTest/java/co/com/uniandes/vinilos/collector/view)
* [**Video de Ejecución de Pruebas E2E**](https://www.loom.com/share/f266c8968f8c4838b94c04a1c5507560?sid=155d4baf-e7c6-4345-b220-b74806d67085)

## Conclusión

El Sprint 3 está diseñado para abordar funcionalidades clave y mejorar el rendimiento general de la aplicación Vinilos. Al finalizar este sprint, esperamos ofrecer una experiencia de usuario más fluida y eficiente, con capacidades mejoradas para interactuar con los coleccionistas en la plataforma.
