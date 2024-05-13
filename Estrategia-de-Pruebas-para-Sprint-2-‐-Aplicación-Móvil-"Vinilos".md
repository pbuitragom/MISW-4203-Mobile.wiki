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
| Sistema| Pruebas de Reconocimiento Automatizadas  | Realizar pruebas aleatorias y exhaustivas para identificar posibles fallos y comportamientos inesperados en la aplicación. |
| Integración  | Pruebas de API y en servidor               | Postman                                     | Evaluar la correcta integración y respuesta de las APIs, verificando la manipulación y recuperación de datos entre el backend y la aplicación móvil. |
| Sistema  | e2e | Espresso (pruebas automatizadas)| Asegurar que las implementaciones y modificaciones recientes no introduzcan fallos en funcionalidades previamente verificadas, manteniendo la integridad y calidad del sistema. |
| Sistema  | Análisis de calidad |Análisis Estático de Código|Desarrollar y ejecutar pruebas de extremo a extremo y de integración de datos para garantizar la integridad y precisión en el manejo de datos.


### 2.5. Distribución de Esfuerzo:
Durante el Sprint 2, se enfocó el esfuerzo en pruebas manuales y automatizadas para validar la funcionalidad y la integración de la aplicación "Vinilos". La distribución de esfuerzo se detalla a continuación:
* Pruebas Unitarias (10%): Se dedicó esta parte del esfuerzo total en pruebas unitarias para validar la lógica y funcionalidad de los componentes del código de manera aislada.
* Pruebas de Integración (5%): Este porcentaje del esfuerzo se destinó a pruebas de integración para evaluar la correcta integración y respuesta de las APIs, verificando la manipulación y recuperación de datos entre el backend y la aplicación móvil.
* Pruebas Funcionales y de Reconocimiento (15%): Se asignó un tiempo del esfuerzo en pruebas funcionales y de reconocimiento, realizando pruebas exploratorias para identificar comportamientos inesperados y garantizar la coherencia en el flujo de datos y la interacción con la interfaz.
* Pruebas de Interfaz de Usuario (20%): Se dedicó este porcentaje del esfuerzo en pruebas de interfaz de usuario para automatizar la interacción con la interfaz de la aplicación y garantizar que todos los elementos de la UI funcionen correctamente bajo escenarios de uso.
* Pruebas de Sistema (10%): Este esfuerzo se destinó a pruebas de sistema para asegurar que las implementaciones y modificaciones recientes no introduzcan fallos en funcionalidades previamente verificadas, manteniendo la integridad y calidad del sistema.
* Pruebas de Aceptación (5%): Se asignó un porcentaje del esfuerzo en pruebas de aceptación para validar que las nuevas funcionalidades implementadas cumplan con los criterios de aceptación establecidos en las historias de usuario.
* Pruebas de Carga y Rendimiento (10%): Un pequeño porcentaje del esfuerzo se dedicó a pruebas de carga y rendimiento para evaluar el comportamiento de la aplicación bajo condiciones de carga y verificar su rendimiento.
* Análisis Estático de Código (15%): Se asignó un porcentaje del esfuerzo en análisis estático de código para desarrollar y ejecutar pruebas de extremo a extremo y de integración de datos, garantizando la integridad y precisión en el manejo de datos.
* Esta distribución de esfuerzo se diseñó siguiendo el modelo de la pirámide invertida, priorizando las pruebas más fundamentales y de mayor impacto en la calidad de la aplicación.

## 2.6. Reporte de experiencia y de resultados de las pruebas Sprint 2

### Pruebas Espresso en Vinilos App

Durante el Sprint 2 de la aplicación "Vinilos", se implementaron nuevas funcionalidades relacionadas con la gestión de performers, álbumes y gestión de menú. A continuación, se detallan los resultados de las pruebas Espresso realizadas en la aplicación:

#### Pruebas en `PerformerActivityTest`

1. **Prueba de Visibilidad del Listado de Performers**
   - Verificar que el listado de performers se muestre correctamente en la pantalla. 
   - **Resultado:** La lista de performers se carga y se muestra adecuadamente.

2. **Prueba de Orden Alfabético de Performers**
   - Comprobar que los performers se ordenen alfabéticamente por nombre.
   - **Resultado:** Los performers aparecen en el orden alfabético correcto, mejorando la navegación y búsqueda de los usuarios.

3. **Prueba de Búsqueda de Performers por Nombre**
   - Realizar una búsqueda por el nombre de un performer.
   - Verificar que el performer buscado aparezca en los resultados.
   - **Resultado:** Al buscar un performer específico, el nombre buscado aparece correctamente en los resultados de búsqueda.

4. **Prueba de Detalle de Performer**
   - Seleccionar un performer para ver su detalle.
   - Comprobar que se cargue correctamente el nombre, imagen y descripción del performer.
   - **Resultado:** Al seleccionar un performer, los detalles como nombre, imagen y descripción se muestran sin errores.

5. **Prueba de Listado de Álbumes del Performer**
   - Navegar al listado de álbumes en los que ha participado el performer.
   - Verificar que se muestren los álbumes correctamente.
   - **Resultado:** Los álbumes en los que ha participado el performer se cargan y se muestran correctamente, proporcionando información completa al usuario.

#### Pruebas en `PerformerDetailActivityTest`

1. **Prueba de Visibilidad del Detalle del Performer**
   - Comprobar que el diseño del detalle del performer, incluido el toolbar, esté presente.
   - **Resultado:** El diseño del detalle del performer, incluyendo la barra de herramientas, se muestra correctamente.

2. **Prueba de Visibilidad de la Imagen en Detalle del Performer**
   - Verificar que la imagen del performer sea visible en el detalle.
   - **Resultado:** La imagen del performer es visible y se muestra sin problemas en la vista de detalle.

3. **Prueba de Visibilidad del Nombre en Detalle del Performer**
   - Asegurar que el nombre del performer esté visible en el detalle.
   - **Resultado:** El nombre del performer es claramente visible en la vista de detalle.

4. **Prueba de Visibilidad de la Descripción en Detalle del Performer**
   - Comprobar que la descripción del performer esté detallada y visible en el detalle.
   - **Resultado:** La descripción del performer se muestra detalladamente y es visible, proporcionando información útil y relevante.

#### Pruebas en `AlbumActivityTest`

1. **Prueba de Visibilidad del Listado de Álbumes**
   - Verificar que el listado de álbumes se muestre correctamente en la pantalla.
   - **Resultado:** La lista de álbumes se carga y se muestra adecuadamente.

2. **Prueba de Detalle de Álbum**
   - Seleccionar un álbum para ver su detalle.
   - Comprobar que se cargue correctamente el nombre, imagen y descripción del álbum.
   - **Resultado:** Al seleccionar un álbum, los detalles como nombre, imagen y descripción se muestran sin errores.

3. **Prueba de Búsqueda de Álbum por Título**
   - Realizar una búsqueda por el título de un álbum.
   - Verificar que el álbum buscado aparezca en los resultados.
   - **Resultado:** Al buscar un álbum específico, el título buscado aparece correctamente en los resultados de búsqueda.

4. **Prueba de Listado de Canciones del Álbum**
   - Navegar al listado de canciones del álbum seleccionado.
   - Verificar que se muestren las canciones correctamente.
   - **Resultado:** Las canciones del álbum seleccionado se cargan y se muestran correctamente, proporcionando información completa al usuario.

#### Gestión de Menú

1. **Accesibilidad y Funcionalidad del Menú**
   - Realizar pruebas para asegurar que los ítems del menú sean accesibles y funcionen correctamente desde la barra de herramientas.
   - **Resultado:** Los ítems del menú son accesibles y funcionan correctamente, permitiendo a los usuarios navegar sin inconvenientes.

2. **Prueba de Enlaces del Menú**
   - Probar la visibilidad y funcionalidad de los enlaces al menú "Settings" y "About".
   - **Resultado:** Los enlaces a "Settings" y "About" son visibles y funcionales, dirigiendo correctamente a los usuarios a las respectivas páginas.

### Resultados Generales de las Pruebas

Todas las pruebas implementadas para las funcionalidades de performers, álbumes y gestión del menú se ejecutaron con éxito. Los elementos de interfaz respondieron adecuadamente a las interacciones, y la navegación entre diferentes partes de la aplicación demostró ser robusta y confiable. Los detalles esenciales, como las imágenes, nombres y descripciones, se cargaron correctamente, proporcionando una experiencia de usuario coherente y satisfactoria.


### Evidencias de Pruebas Expresso
* [**Código Script/Casos de Pruebas**](https://github.com/pbuitragom/MISW-4203-Mobile/tree/main/app/src/androidTest/java/co/com/uniandes/vinilos)
* [**Video de Ejecución de Pruebas E2E**](https://www.loom.com/share/a9d211c8397c4921b6da26ce99491d65?sid=74158bcf-ddd2-46b1-ac5d-813450e15ba7)

### Resultados de Analisis de Desempeño y Microoptimizaciones 
* [**Reporte de Analisis de desempeño y Reporte de Perfilamiento de Aplicación - Android Profiler - Performance**](https://github.com/pbuitragom/MISW-4203-Mobile/wiki/Informe-Final-de-An%C3%A1lisis-de-Desempe%C3%B1o-%E2%80%90-Sprint-2-%E2%80%90-Iteraci%C3%B3n-2-en-Vinilos)
* [**Reporte de Microoptimizaciones**](https://github.com/pbuitragom/MISW-4203-Mobile/wiki/Reporte-de-Microoptimizaciones-para-la-Aplicaci%C3%B3n-%22Vinilos%22)  
* [**Reporte de Uso hilos/Co-rutinas - ANRs**](https://github.com/pbuitragom/MISW-4203-Mobile/wiki/Reporte-del-Uso-de-Hilos-Co‐rutinas-en-Vinilos)

### 2.6.3. Gestión de defectos
Se utiliza un enfoque para la gestión de defectos, con un proceso de seguimiento y resolución de issues documentado en el repositorio de GitHub:
[Repositorio de Issues](https://github.com/pbuitragom/MISW-4203-Mobile/issues?q=is%3Aissue+is%3Aopen+label%3Abug)
