# Estrategia de Pruebas para Sprint 3 - Aplicación Móvil "Vinilos"


## 1. Aplicación Bajo Pruebas

### 1.1. Nombre Aplicación:
Vinilos Mobile App

### 1.2. Versión:
v0.0.3

### 1.3. Descripción:
La aplicación Vinilos ofrece una plataforma intuitiva que permite a los usuarios explorar y descubrir música a través de un catálogo de álbumes, artistas y  coleccionistas promoviendo una experiencia auditiva enriquecedora.

### 1.4. Funcionalidades Core:
- Exploración de un catálogo de álbumes completo.
- Búsqueda dinámica de álbumes por nombre.
- Visualización detallada de cada álbum incluyendo información como portada, tracks y artistas.
- Consulta el listado de artistas.
- Consulta la información detallada de un artista.
- Gestión de menú.
- Consultar el listad de artista.
- Consulta la información detallada de un coleccionista. 
- Crea un coleccionista. 

### 1.5. Diagramas de Arquitectura:
* [**Diseño arquitectónico**](https://github.com/pbuitragom/MISW-4203-Mobile/wiki/Dise%C3%B1o-Arquitect%C3%B3nico-Sprint-3-%E2%80%90-Vinilos)
  * [**Diseño de UX/UI**](https://www.figma.com/proto/jrm7H4gss8AXtnhRC3Ar2L/Material-3-Design-Kit-(Community)?node-id=57-47160&scaling=min-zoom&page-id=11%3A1833&starting-point-node-id=57%3A47160)
    * [**Prototipo digital - Wireframe navegable**](https://www.figma.com/proto/jrm7H4gss8AXtnhRC3Ar2L/Material-3-Design-Kit-(Community)?node-id=57-47160&scaling=min-zoom&page-id=11%3A1833&starting-point-node-id=57%3A47160)
    * [**Modelo de Navegación**](https://github.com/pbuitragom/MISW-4203-Mobile/wiki/Modelo-de-Navegaci%C3%B3n)
    * [**Diagramas de Clases**](https://github.com/pbuitragom/MISW-4203-Mobile/assets/142732610/7113d2ae-9206-406b-8d7f-2d9675f83a9b)
    * [**Diagrama de Componentes**](https://github.com/pbuitragom/MISW-4203-Mobile/assets/142732610/e5578b0b-647f-411d-97ad-986565e10c0c)
    * [**Diagrama de Paquetes**](https://github.com/pbuitragom/MISW-4203-Mobile/assets/142732610/d5cb3fdd-e180-40f5-b726-61b20fe8308b)

## 2. Contexto de la Estrategia de Pruebas

### 2.1. Objetivos:
Garantizar la fiabilidad y la usabilidad de la aplicación, asegurando que las funcionalidades core cumplen con las expectativas del usuario y los requisitos de negocio. Asegurar que las nuevas funcionalidades implementadas en el Sprint 3 funcionen correctamente y sean fáciles de usar. Adicionalmente implementar pruebas y mejoras en la accesibilidad. 

### 2.2. Duración de la Iteración de Pruebas:
2 semanas, alineados con la duración del Sprint 3 del proyecto.

### 2.3. Presupuesto de Pruebas:
| Recurso                    | Total de horas | Costo Por Hora (USD) | Costo Total (USD) |
|----------------------------|----------------|----------------------|-------------------|
| Desarrollador Senior       | 12             | $80                  | $960              |
| Analista de Pruebas        | 12             | $70                  | $840              |
| Automatizador de Pruebas   | 12             | $70                  | $840              |
| Equipo de Pruebas          | 12             | $60                  | $720              |
| Máquinas Virtuales en GCP  | 40 horas       | $200 (estimado)      | $800              |
| **Total**                  | 48             |                      | $4,160            |

#### 2.3.1. Recursos Humanos:
El equipo de pruebas está compuesto por un Desarrollador Senior, un Analista de Pruebas, un Automatizador de Pruebas y un miembro del Equipo de Pruebas, todos dedicando 12 horas a lo largo de las dos semanas del sprint 3.

#### 2.3.2. Recursos Computacionales:
- **Dispositivos Android Físicos:** Varios dispositivos con diferentes versiones del sistema operativo Android 14.
- **Emuladores Android:** Configurados en un entorno de desarrollo integrado (IDE).
- **Herramientas de Virtualización y Contenedorización:** Docker y otras herramientas similares.
- **Sistemas de Seguimiento de Errores:** Issues de GitHub.

### 2.4. TNT (Técnicas, Niveles y Tipos) de Pruebas:
| Nivel      | Tipo                                 | Técnica                     | Objetivo Relacionado                                                                                  |
|------------|--------------------------------------|-----------------------------|-------------------------------------------------------------------------------------------------------|
| Sistema    | Pruebas Unitarias                    | JUnit                       | Validar la lógica y funcionalidad de los componentes del código de manera aislada.                     |
| Sistema    | Pruebas de Interfaz de Usuario UI    | Espresso                    | Automatizar la interacción con la interfaz de la aplicación.                                           |
| Sistema    | Funcional y Pruebas Manuales         | Pruebas Manuales exploratorias | Realizar pruebas exploratorias para identificar comportamientos inesperados.                   |
| Sistema    | Pruebas de Reconocimiento Automatizadas | Pruebas de Reconocimiento| Realizar pruebas aleatorias y exhaustivas.                                                             |
| Integración| Pruebas de API y en servidor         | Postman                     | Evaluar la correcta integración y respuesta de las APIs.                                               |
| Sistema    | e2e                                  | Espresso (pruebas automatizadas) | Asegurar que las implementaciones recientes no introduzcan fallos en funcionalidades previamente verificadas. |
| Sistema    | Análisis de calidad                  | Análisis Estático de Código | Desarrollar y ejecutar pruebas de extremo a extremo y de integración de datos.                         |
| Sistema    | Pruebas de Accesibilidad             | Firebase                         | Asegurar que la aplicación sea accesible para usuarios con discapacidades.                            |

### 2.5. Distribución de Esfuerzo:
| Actividad                         | Esfuerzo (%) |
|-----------------------------------|--------------|
| Pruebas Unitarias                 | 10%          |
| Pruebas de Integración            | 5%           |
| Pruebas Funcionales y de Reconocimiento | 15%          |
| Pruebas de Interfaz de Usuario    | 20%          |
| Pruebas de Sistema                | 10%          |
| Pruebas de Aceptación             | 5%           |
| Pruebas de Carga y Rendimiento    | 10%          |
| Análisis Estático de Código       | 15%          |
| Pruebas de Accesibilidad          | 10%          |

Esta distribución de esfuerzo se diseñó siguiendo el modelo de la pirámide invertida, priorizando las pruebas más fundamentales y de mayor impacto en la calidad de la aplicación.

### 2.6. Reporte de Experiencia y de Resultados de las Pruebas Sprint 3

#### Pruebas Espresso en Vinilos App:
Durante el Sprint 3 de la aplicación "Vinilos", se implementaron nuevas funcionalidades relacionadas con la gestión de coleccionistas y performers. A continuación, se detallan los resultados de las pruebas Espresso realizadas en la aplicación:

#### Pruebas en `CollectorActivityTest`:
- **Prueba de Visibilidad del Listado de Coleccionistas:** Verificar que el listado de coleccionistas se muestre correctamente en la pantalla.
- **Prueba de Orden Alfabético de Coleccionistas:** Comprobar que los coleccionistas se ordenen alfabéticamente por nombre.
- **Prueba de Búsqueda de Coleccionistas por Nombre:** Realizar una búsqueda por el nombre de un coleccionista y verificar que el coleccionista buscado aparezca en los resultados.
- **Prueba de Detalle de Coleccionista:** Seleccionar un coleccionista para ver su detalle y comprobar que se cargue correctamente el nombre, imagen y descripción del coleccionista.

#### Pruebas en `CollectorDetailActivityTest`:
- **Prueba de Visibilidad del Detalle del Coleccionista:** Comprobar que el diseño del detalle del coleccionista, incluido el toolbar, esté presente.
- **Prueba de Visibilidad de la Imagen en Detalle del Coleccionista:** Verificar que la imagen del coleccionista sea visible en el detalle.
- **Prueba de Visibilidad del Nombre en Detalle del Coleccionista:** Asegurar que el nombre del coleccionista esté visible en el detalle.
- **Prueba de Visibilidad de la Descripción en Detalle del Coleccionista:** Comprobar que la descripción del coleccionista esté detallada y visible en el detalle.

#### Pruebas en `CreateCollectorActivityTest`:
- **Prueba de Visibilidad de la Pantalla de Creación de Coleccionista:** Comprobar que el formulario de creación de coleccionista se muestre correctamente.
- **Prueba de Validación de Campos:** Verificar que todos los campos del formulario de creación de coleccionista sean obligatorios.
- **Prueba de Creación de Coleccionista:** Navegar a la pantalla de creación de coleccionista, llenar el formulario y verificar que el nuevo coleccionista sea creado correctamente.


#### Evidencias de Pruebas Espresso:
* [**Código Script/Casos de Pruebas**](https://github.com/pbuitragom/MISW-4203-Mobile/tree/main/app/src/androidTest/java/co/com/uniandes/vinilos/collector/view)
* [**Video de Ejecución de Pruebas E2E**](https://www.loom.com/share/f266c8968f8c4838b94c04a1c5507560?sid=155d4baf-e7c6-4345-b220-b74806d67085)

### Pruebas de Accesibilidad:
Se realizaron pruebas de accesibilidad utilizando la herramienta AXE para asegurar que la aplicación sea accesible para usuarios con discapacidades. Las pruebas incluyeron la verificación de:

- **Compatibilidad con lectores de pantalla:** Asegurando que todos los elementos interactivos sean accesibles mediante lectores de pantalla.
- **Contraste de color:** Verificación del contraste de color en todos los elementos de la UI para garantizar la legibilidad.
- **Navegación mediante teclado:** Asegurando que todas las funciones sean accesibles mediante navegación por teclado.
- **Etiquetas y roles accesibles:** Verificación de que todos los elementos de la UI tengan etiquetas y roles apropiados para la accesibilidad.

Las mejoras realizadas y las estrategias de pruebas implementadas han permitido asegurar que la aplicación "Vinilos" no solo cumpla con los requisitos funcionales, sino que también proporcione una experiencia accesible y de alta calidad a todos los usuarios.


## Análisis de Desempeño en Actividades de Collector

## Resultados Generales
El análisis de la actividad CollectorActivity reveló un uso inicial elevado de CPU al cargar más de 10,000 registros, pero optimizamos el desarrollo, reduciendo significativamente el uso de la CPU. No se encontraron marcos inestables, lo que garantiza un desplazamiento fluido en la interfaz de usuario. El hilo principal pasó la mayor parte del tiempo en estado "Sleeping" (85.24%), indicando una espera por operaciones de entrada/salida y optimización del uso de CPU.

#### En CollectorDetailActivity, observamos un alto uso inicial de CPU al cargar detalles de coleccionistas, pero la actividad gestionó eficientemente la carga de datos. Los hilos mostraron un buen manejo de entrada/salida, pasando la mayor parte del tiempo en estado "Runnable" (56.95%) y "Sleeping" (24.36%). En CollectorCreateActivity, aunque inicialmente la CPU mostró un uso elevado por la creación de datos, la actividad no causó problemas visibles de rendimiento, optimizando el tiempo del hilo en estado "Sleeping" (66.12%).

#### Pruebas en Firebase Test Lab
* General:
* Nombre de la Prueba: Prueba Robo
* Resultado General: Correcta, con 0 errores y 9 pruebas correctas en 9 dispositivos.
* Dispositivos probados:
  * Pixel 5: Uso de CPU variable con picos regulares entre 5% y 10%. Memoria inicial de 50 KiB incrementando hasta 200 KiB.
  * AQUOS sense2 SH-01L: Uso de CPU variable con picos regulares entre 5% y 15%. Memoria inicial de 50 KiB incrementando hasta 200 KiB.
  * Galaxy A03s: Uso de CPU variable con picos regulares entre 5% y 15%. Memoria inicial de 50 KiB incrementando hasta 200 KiB.

* Las actividades manejan eficientemente la carga y creación de datos, sin causar problemas significativos de rendimiento visibles al usuario. La mayoría del tiempo del hilo está en estado de "Sleeping", lo que sugiere un buen manejo de entrada/salida y optimización del uso de CPU. Es importante seguir monitoreando el rendimiento en diferentes escenarios para asegurar un desempeño consistente.


#### Gestión de Defectos:
Se utiliza un enfoque para la gestión de defectos, con un proceso de seguimiento y resolución de issues documentado en el repositorio de GitHub: [Repositorio de Issues](https://github.com/pbuitragom/MISW-4203-Mobile/issues)