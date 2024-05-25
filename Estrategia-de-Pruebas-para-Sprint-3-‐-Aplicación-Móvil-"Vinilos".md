# Estrategia de Pruebas para Sprint 3 - Aplicación Móvil "Vinilos"


## 1. Aplicación Bajo Pruebas

### 1.1. Nombre Aplicación:
Vinilos Mobile App

### 1.2. Versión:
v0.0.3

### 1.3. Descripción:
La aplicación Vinilos ofrece una plataforma intuitiva que permite a los usuarios explorar y descubrir música a través de un catálogo de álbumes, artistas promoviendo una experiencia auditiva enriquecedora.

### 1.4. Funcionalidades Core:
- Exploración de un catálogo de álbumes completo.
- Búsqueda dinámica de álbumes por nombre.
- Visualización detallada de cada álbum incluyendo información como portada, tracks y artistas.
- Consulta el listado de artistas.
- Consulta la información detallada de un artista.
- Gestión de menú.

### 1.5. Diagramas de Arquitectura:
- Diseño arquitectónico
- Diseño de UX/UI
- Prototipo digital - Wireframe navegable
- Modelo de Navegación
- Diagramas de Clases
- Diagrama de Componentes
- Diagrama de Paquetes

## 2. Contexto de la Estrategia de Pruebas

### 2.1. Objetivos:
Garantizar la fiabilidad y la usabilidad de la aplicación, asegurando que las funcionalidades core cumplen con las expectativas del usuario y los requisitos de negocio. Asegurar que las nuevas funcionalidades implementadas en el Sprint 2 funcionen correctamente y sean fáciles de usar.

### 2.2. Duración de la Iteración de Pruebas:
2 semanas, alineados con la duración del Sprint 2 del proyecto.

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
El equipo de pruebas está compuesto por un Desarrollador Senior, un Analista de Pruebas, un Automatizador de Pruebas y un miembro del Equipo de Pruebas, todos dedicando 12 horas a lo largo de las dos semanas del sprint.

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
| Sistema    | Funcional y Pruebas Manuales         | Pruebas Manuales de Reconocimiento | Realizar pruebas exploratorias para identificar comportamientos inesperados.                   |
| Sistema    | Pruebas de Reconocimiento Automatizadas | Firebase Test/Lab           | Realizar pruebas aleatorias y exhaustivas.                                                             |
| Integración| Pruebas de API y en servidor         | Postman                     | Evaluar la correcta integración y respuesta de las APIs.                                               |
| Sistema    | e2e                                  | Espresso (pruebas automatizadas) | Asegurar que las implementaciones recientes no introduzcan fallos en funcionalidades previamente verificadas. |
| Sistema    | Análisis de calidad                  | Análisis Estático de Código | Desarrollar y ejecutar pruebas de extremo a extremo y de integración de datos.                         |
| Sistema    | Pruebas de Accesibilidad             | AXE                         | Asegurar que la aplicación sea accesible para usuarios con discapacidades.                            |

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
- Código Script/Casos de Pruebas
- Video de Ejecución de Pruebas E2E

### Pruebas de Accesibilidad:
Se realizaron pruebas de accesibilidad utilizando la herramienta AXE para asegurar que la aplicación sea accesible para usuarios con discapacidades. Las pruebas incluyeron la verificación de:

- **Compatibilidad con lectores de pantalla:** Asegurando que todos los elementos interactivos sean accesibles mediante lectores de pantalla.
- **Contraste de color:** Verificación del contraste de color en todos los elementos de la UI para garantizar la legibilidad.
- **Navegación mediante teclado:** Asegurando que todas las funciones sean accesibles mediante navegación por teclado.
- **Etiquetas y roles accesibles:** Verificación de que todos los elementos de la UI tengan etiquetas y roles apropiados para la accesibilidad.

Evidencias de Pruebas de Accesibilidad:
- Reportes generados por la herramienta AXE.
- Capturas de pantalla de las pruebas de accesibilidad.
- Videos de ejecución de pruebas de accesibilidad.

Las mejoras realizadas y las estrategias de pruebas implementadas han permitido asegurar que la aplicación "Vinilos" no solo cumpla con los requisitos funcionales, sino que también proporcione una experiencia accesible y de alta calidad a todos los usuarios.

#### Gestión de Defectos:
Se utiliza un enfoque para la gestión de defectos, con un proceso de seguimiento y resolución de issues documentado en el repositorio de GitHub: [Repositorio de Issues](https://github.com/pbuitragom/MISW-4203-Mobile/issues)