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
| Sistema    | Pruebas de Reconocimiento Automatizadas | Pruebas de Reconocimiento con Firebase | Realizar pruebas aleatorias y exhaustivas.                                                             |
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
Durante el Sprint 3 de la aplicación "Vinilos", se implementaron nuevas funcionalidades relacionadas con la gestión de coleccionistas. A continuación, se detallan los resultados de las pruebas Espresso realizadas en la aplicación:

### Pruebas en CollectorActivityTest

1. **Prueba de Visibilidad del Toolbar**
   - Verificamos que el toolbar se mostrara correctamente en la pantalla.
   
2. **Prueba de Visibilidad del Listado de Coleccionistas**
   - Comprobamos que el listado de coleccionistas se mostrara correctamente en la pantalla.
   
3. **Prueba de Visibilidad del menú de Búsqueda**
   - Verificamos que el menú de búsqueda estuviera visible.
   
4. **Prueba de Funcionalidad de Búsqueda**
   - Realizamos una búsqueda por el nombre de un coleccionista y verificamos que el coleccionista buscado apareciera en los resultados.
   
5. **Prueba de Navegación al Detalle del Coleccionista**
   - Seleccionamos un coleccionista para ver su detalle y comprobamos que se cargara correctamente el coleccionista.

### Pruebas en CollectorDetailActivityTest

1. **Prueba de Visibilidad del Detalle del Coleccionista**
   - Comprobamos que el diseño del detalle del coleccionista, incluido el toolbar, estuviera presente.
   
2. **Prueba de Visibilidad de la Imagen en Detalle del Coleccionista**
   - Verificamos que la imagen del coleccionista fuera visible en el detalle.
   
3. **Prueba de Visibilidad del Email del Coleccionista**
   - Aseguramos que el email del coleccionista estuviera visible en el detalle.
   
4. **Prueba de Visibilidad del Teléfono del Coleccionista**
   - Comprobamos que el teléfono del coleccionista estuviera visible en el detalle.

### Pruebas en CreateCollectorActivityTest

1. **Prueba de Visibilidad de la Pantalla de Creación de Coleccionista**
   - Comprobamos que el formulario de creación de coleccionista se mostrara correctamente.
   
2. **Prueba de Ingreso del Nombre del Coleccionista**
   - Verificamos que se pudiera ingresar el nombre del coleccionista correctamente.
   
3. **Prueba de Ingreso del Teléfono del Coleccionista**
   - Verificamos que se pudiera ingresar el teléfono del coleccionista correctamente.
   
4. **Prueba de Ingreso del Email del Coleccionista**
   - Verificamos que se pudiera ingresar el email del coleccionista correctamente.
   
5. **Prueba de Funcionalidad del Botón Guardar**
   - Llenamos el formulario de creación de coleccionista y verificamos que se pudiera guardar correctamente.
   
6. **Prueba de Guardado y Búsqueda del Coleccionista por Nombre**
   - Creamos un nuevo coleccionista y luego realizamos una búsqueda por su nombre para verificar que el coleccionista fuera creado y encontrado correctamente.

### Pruebas en PerformerActivityTest

1. **Prueba de Visibilidad del Título del Performer**
   - Verificamos que el título del performer se mostrara correctamente en la pantalla.
   
2. **Prueba de Visibilidad de la Lista de Performers**
   - Comprobamos que la lista de performers fuera visible en la pantalla.
   
3. **Prueba de Visibilidad de la Barra de Búsqueda**
   - Verificamos que la barra de búsqueda estuviera visible y funcional.
   
4. **Prueba de Visibilidad de los Detalles del Performer en la Búsqueda**
   - Realizamos una búsqueda por "Gustavo" y verificamos que se mostraran los detalles del performer, como la imagen y el título.

### Pruebas en PerformerDetailActivityTest

1. **Prueba de Visibilidad del Detalle del Performer**
   - Verificamos que el detalle del performer, incluida la imagen y la descripción, fuera visible.
   
2. **Prueba de Visibilidad de la Imagen del Performer**
   - Aseguramos que la imagen del performer fuera visible en el detalle.
   
3. **Prueba de Visibilidad de la Descripción del Performer**
   - Comprobamos que la descripción del performer estuviera detallada y visible en el detalle.
   
4. **Prueba de Visibilidad de la Fecha de Nacimiento del Performer**
   - Verificamos que la fecha de nacimiento del performer fuera visible.

### Pruebas en AlbumViewModelTest

1. **Prueba de Carga Correcta de Álbumes**
   - Observamos los datos de álbumes en el ViewModel y verificamos que se notificara correctamente a los observadores sobre la carga de datos.

Las pruebas realizadas durante el Sprint 3 en la aplicación Vinilos permitieron verificar la correcta implementación y visibilidad de las nuevas funcionalidades relacionadas con la gestión de coleccionistas. Las pruebas de visibilidad y funcionalidad garantizaron que los componentes principales estuvieran presentes y operativos, proporcionando una base sólida para futuras mejoras y desarrollos en la aplicación. 

## Evidencias de Pruebas Espresso ‐ Sprint 3:
* [**Código Script/Casos de Pruebas**](https://github.com/pbuitragom/MISW-4203-Mobile/tree/main/app/src/androidTest/java/co/com/uniandes/vinilos/collector/view)
* [**Video de Ejecución de Pruebas E2E**](https://www.loom.com/share/f266c8968f8c4838b94c04a1c5507560?sid=155d4baf-e7c6-4345-b220-b74806d67085)


## Hilos Co‐rutinas para Evitar “Application Not Responding Errors” (ANRs) ‐ Sprint 3
* [**Reporte del Uso de Hilos Co‐rutinas para Evitar “Application Not Responding Errors” (ANRs) en "Vinilos" Sprint 3 ‐ Iteración 3**](https://github.com/pbuitragom/MISW-4203-Mobile/wiki/Reporte-del-Uso-de-Hilos-Co%E2%80%90rutinas-para-Evitar-%E2%80%9CApplication-Not-Responding-Errors%E2%80%9D-(ANRs)-en-%22Vinilos%22-Sprint-3-%E2%80%90-Iteraci%C3%B3n-3)

## Accesibilidad ‐ Sprint 3
* [**Reporte de Accesibilidad en "Vinilos" Sprint 3 ‐ Iteración 3**](https://github.com/pbuitragom/MISW-4203-Mobile/wiki/Reporte-de-Accesibilidad-en-%22Vinilos%22-Sprint-3-%E2%80%90-Iteraci%C3%B3n-3)

## Análisis de Desempeño ‐ Sprint 3
* [**Informe Final de Análisis de Desempeño ‐ Sprint 3 ‐ Iteración 3 en "Vinilos"**](https://github.com/pbuitragom/MISW-4203-Mobile/wiki/Informe-Final-de-An%C3%A1lisis-de-Desempe%C3%B1o-%E2%80%90-Sprint-3-%E2%80%90-Iteraci%C3%B3n-3-en-%22Vinilos%22)


### Gestión de Defectos:
Se utiliza un enfoque para la gestión de defectos, con un proceso de seguimiento y resolución de issues documentado en el repositorio de GitHub: [Repositorio de Issues](https://github.com/pbuitragom/MISW-4203-Mobile/issues)