# Estrategia de Pruebas para Sprint 2 - Aplicación Móvil "Vinilos"

## 1. Aplicación Bajo Pruebas

### 1.1. Nombre Aplicación:
Vinilos Mobile App

### 1.2. Versión:
v0.0.2

### 1.3. Descripción:
La aplicación Vinilos ofrece una plataforma intuitiva que permite a los usuarios explorar y descubrir música a través de un catálogo de álbumes, artistas promoviendo una experiencia auditiva enriquecedora.


### 1.4. Funcionalidades Core:
- Exploración de un catálogo de álbumes completo.
- Búsqueda dinámica de álbumes por nombre.
- Visualización detallada de cada álbum incluyendo información como portada, tracks y artistas.
- Consulta el listado de artistas.
- Consulta la información detallada de un artista 
- Gestión de menú 

### 1.5. Diagramas de Arquitectura:
* [**Diseño arquitectónico**](https://github.com/pbuitragom/MISW-4203-Mobile/wiki/Dise%C3%B1o-Arquitect%C3%B3nico-Sprint-1-%E2%80%90-Vinilos) 
  * [**Diseño de UX/UI**](https://www.figma.com/proto/jrm7H4gss8AXtnhRC3Ar2L/Material-3-Design-Kit-(Community)?node-id=57-47160&scaling=min-zoom&page-id=11%3A1833&starting-point-node-id=57%3A47160)
  * [**Prototipo digital - Wireframe navegable**](https://www.figma.com/proto/jrm7H4gss8AXtnhRC3Ar2L/Material-3-Design-Kit-(Community)?node-id=57-47160&scaling=min-zoom&page-id=11%3A1833&starting-point-node-id=57%3A47160)
  * [**Modelo de Navegación**](https://github.com/pbuitragom/MISW-4203-Mobile/wiki/Modelo-de-Navegaci%C3%B3n)
  * [**Diagramas de Clases**](https://github.com/pbuitragom/MISW-4203-Mobile/assets/142732610/0bfa1bc0-bd0f-4b8a-a891-83191d5fa3b9)
  * [**Diagrama de Componentes**](https://github.com/pbuitragom/MISW-4203-Mobile/assets/142732610/283ba833-da26-4bdd-accd-d3fb5dc2ba28)
  * [**Diagrama de Paquetes**](https://github.com/pbuitragom/MISW-4203-Mobile/assets/142732610/8d3dcda1-7410-4927-8c8b-5da25ec87612)

## 2. Contexto de la estrategia de pruebas

### 2.1. Objetivos:
Garantizar la fiabilidad y la usabilidad de la aplicación, asegurando que las funcionalidades core cumplen con las expectativas del usuario y los requisitos de negocio.
Asegurar que las nuevas funcionalidades implementadas en el Sprint 2 funcionen correctamente y sean fáciles de usar.

### 2.2. Duración de la iteración de pruebas:
2 semanas, alineados con la duración del Sprint 2 del proyecto..

### 2.3. Presupuesto de pruebas:

| Recurso                      | Total de horas          | Costo Por Hora (USD) | Costo Total (USD) |
|------------------------------|-------------------------|----------------------|-------------------|
| Desarrollador Senior         | 12                      | $80                  | $960              |
| Analista de Pruebas          | 12                      | $70                  | $840              |
| Automatizador de Pruebas     | 12                      | $70                  | $840              |
| Equipo de Pruebas            | 12                      | $60                  | $720              |
| Máquinas Virtuales en GCP    | 40 horas (estimado)    | $200 (costo total estimado) | $800       |
| **Total**                    | **48**                  |                      | **$4,160**       |


### 2.3.1. Recursos Humanos:
El equipo de pruebas está compuesto por un Desarrollador Senior, un Analista de Pruebas, un Automatizador de Pruebas y un miembro del Equipo de Pruebas, todos dedicando 12 horas a lo largo de las dos semanas del sprint.


### 2.3.2. Recursos Computacionales:

Para la ejecución de las pruebas, el equipo de contó con la siguiente infraestructura y herramientas:

- **Dispositivos Android Físicos**: Se dispone de varios dispositivos con diferentes versiones del sistema operativo Android 14, lo que permite realizar pruebas de compatibilidad y rendimiento en un entorno real y diverso.

- **Emuladores Android**: Utilizamos emuladores configurados en un entorno de desarrollo integrado (IDE) para simular una amplia gama de dispositivos y tamaños de pantalla, facilitando así las pruebas de usabilidad y diseño.

- **Herramientas de Virtualización y Contenedorización**: Empleamos Docker y otras herramientas similares para crear entornos de pruebas consistentes y aislados, lo que asegura que las pruebas se ejecuten en un entorno limpio y controlado.

- **Sistemas de Seguimiento de Errores**: Usamos sistemas de issues de GitHub para el seguimiento y gestión de errores detectados durante las pruebas, lo que permitió una colaboración efectiva entre los equipos de desarrollo y QA para la resolución de problemas.


### 2.4. TNT (Técnicas, Niveles y Tipos) de pruebas:

| Nivel        | Tipo                          | Técnica                                     | Objetivo Relacionado                                                                                                    |
|--------------|-------------------------------|---------------------------------------------|-------------------------------------------------------------------------------------------------------------------------|
| Sistema | Pruebas Unitarias             | JUnit                                       | Validar la lógica y funcionalidad de los componentes del código de manera aislada, asegurando su correcto funcionamiento y robustez. |
| Sistema | Pruebas de Interfaz de Usuario UI| Espresso                                    | Automatizar la interacción con la interfaz de la aplicación para garantizar que todos los elementos UI funcionen correctamente bajo escenarios de uso. |
| Sistema| Funcional y Pruebas Manuales              | Pruebas Manuales de Reconocimiento         | Realizar pruebas exploratorias para identificar comportamientos inesperados y garantizar la coherencia en el flujo de datos y la interacción con la interfaz. |
| Sistema| Pruebas de Reconocimiento Automatizadas  | Monkey Testing                              | Realizar pruebas aleatorias y exhaustivas para identificar posibles fallos y comportamientos inesperados en la aplicación. |
| Integración  | Pruebas de API y en servidor               | Postman                                     | Evaluar la correcta integración y respuesta de las APIs, verificando la manipulación y recuperación de datos entre el backend y la aplicación móvil. |
| Sistema  | e2e | Espresso (pruebas automatizadas)| Asegurar que las implementaciones y modificaciones recientes no introduzcan fallos en funcionalidades previamente verificadas, manteniendo la integridad y calidad del sistema. |
| Sistema  | Análisis de calidad |Análisis Estático de Código|Desarrollar y ejecutar pruebas de extremo a extremo y de integración de datos para garantizar la integridad y precisión en el manejo de datos.


### 2.5. Distribución de Esfuerzo:
Durante el Sprint 2, se enfocó el esfuerzo en pruebas manuales y automatizadas para validar la funcionalidad y la integración de la aplicación "Vinilos". La distribución de esfuerzo se detalla a continuación:

Pruebas Unitarias (10%): Se dedicó esta parte del esfuerzo total en pruebas unitarias para validar la lógica y funcionalidad de los componentes del código de manera aislada.
Pruebas de Integración (5%): Este porcentaje del esfuerzo se destinó a pruebas de integración para evaluar la correcta integración y respuesta de las APIs, verificando la manipulación y recuperación de datos entre el backend y la aplicación móvil.
Pruebas Funcionales y de Reconocimiento (15%): Se asignó un tiempo del esfuerzo en pruebas funcionales y de reconocimiento, realizando pruebas exploratorias para identificar comportamientos inesperados y garantizar la coherencia en el flujo de datos y la interacción con la interfaz.
Pruebas de Interfaz de Usuario (20%): Se dedicó este porcentaje del esfuerzo en pruebas de interfaz de usuario para automatizar la interacción con la interfaz de la aplicación y garantizar que todos los elementos de la UI funcionen correctamente bajo escenarios de uso.
Pruebas de Sistema (10%): Este esfuerzo se destinó a pruebas de sistema para asegurar que las implementaciones y modificaciones recientes no introduzcan fallos en funcionalidades previamente verificadas, manteniendo la integridad y calidad del sistema.
Pruebas de Aceptación (5%): Se asignó un porcentaje del esfuerzo en pruebas de aceptación para validar que las nuevas funcionalidades implementadas cumplan con los criterios de aceptación establecidos en las historias de usuario.
Pruebas de Carga y Rendimiento (10%): Un pequeño porcentaje del esfuerzo se dedicó a pruebas de carga y rendimiento para evaluar el comportamiento de la aplicación bajo condiciones de carga y verificar su rendimiento.
Análisis Estático de Código (15%): Se asignó un porcentaje del esfuerzo en análisis estático de código para desarrollar y ejecutar pruebas de extremo a extremo y de integración de datos, garantizando la integridad y precisión en el manejo de datos.
Esta distribución de esfuerzo se diseñó siguiendo el modelo de la pirámide invertida, priorizando las pruebas más fundamentales y de mayor impacto en la calidad de la aplicación.

## 2.6. Reporte de experiencia y de resultados de las pruebas Sprint 1 

### Pruebas Espresso en Vinilos App

Durante el Sprint 2 de la aplicación "Vinilos", se implementaron nuevas funcionalidades relacionadas con la gestión de performers. A continuación, se detallan los resultados de las pruebas Espresso realizadas en la aplicación:

#### Pruebas en `PerformerActivityTest`

1. **Prueba de Visibilidad del Listado de Performers**
   - Verificar que el listado de performers se muestre correctamente en la pantalla.

2. **Prueba de Orden Alfabético de Performers**
   - Comprobar que los performers se ordenen alfabéticamente por nombre.

3. **Prueba de Búsqueda de Performers por Nombre**
   - Realizar una búsqueda por el nombre de un performer.
   - Verificar que el performer buscado aparezca en los resultados.

4. **Prueba de Detalle de Performer**
   - Seleccionar un performer para ver su detalle.
   - Comprobar que se cargue correctamente el nombre, imagen y descripción del performer.

5. **Prueba de Listado de Álbumes del Performer**
   - Navegar al listado de álbumes en los que ha participado el performer.
   - Verificar que se muestren los álbumes correctamente.

#### Pruebas en `PerformerDetailActivityTest`

1. **Prueba de Visibilidad del Detalle del Performer**
   - Comprobar que el diseño del detalle del performer, incluido el toolbar, esté presente.

2. **Prueba de Visibilidad de la Imagen en Detalle del Performer**
   - Verificar que la imagen del performer sea visible en el detalle.

3. **Prueba de Visibilidad del Nombre en Detalle del Performer**
   - Asegurar que el nombre del performer esté visible en el detalle.

4. **Prueba de Visibilidad de la Descripción en Detalle del Performer**
   - Comprobar que la descripción del performer esté detallada y visible en el detalle.



### Evidencias de Pruebas Expresso

* [**Código Script/Casos de Pruebas**]()
* [Video de Ejecución de Pruebas E2E]()

### 2.6.3. Gestión de defectos
Se utiliza un enfoque para la gestión de defectos, con un proceso de seguimiento y resolución de issues documentado en el repositorio de GitHub:
[Repositorio de Issues](https://github.com/pbuitragom/MISW-4203-Mobile/issues?q=is%3Aissue+is%3Aopen+label%3Abug)
