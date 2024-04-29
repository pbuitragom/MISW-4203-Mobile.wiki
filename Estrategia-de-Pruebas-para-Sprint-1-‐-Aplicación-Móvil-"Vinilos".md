# Estrategia de Pruebas para Sprint 1 - Aplicación Móvil "Vinilos"

## 1. Aplicación Bajo Pruebas

### 1.1. Nombre Aplicación:
Vinilos Mobile App

### 1.2. Versión:
v0.0.1

### 1.3. Descripción:
La aplicación Vinilos ofrece una plataforma intuitiva que permite a los usuarios explorar y descubrir música a través de un catálogo de álbumes, promoviendo una experiencia auditiva enriquecedora.

### 1.4. Funcionalidades Core:
- Exploración de un catálogo de álbumes completo.
- Búsqueda dinámica de álbumes por nombre.
- Visualización detallada de cada álbum incluyendo información como portada, tracks y artistas.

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

### 2.2. Duración de la iteración de pruebas:
2 semanas, alineados con la duración del Sprint 1 del proyecto.

### 2.3. Presupuesto de pruebas:

| Recurso                 | Total de horas | Costo Por Hora (USD) | Costo Total (USD) |
|-------------------------|----------------|----------------------|-------------------|
| Desarrollador Senior    | 12             | $80                  | $960              |
| Analista de Pruebas     | 12             | $70                  | $840              |
| Automatizador de Pruebas| 12             | $70                  | $840              |
| Equipo de Pruebas       | 12             | $60                  | $720              |
| **Total**               | **48**         |                      | **$3,360**        |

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
| Integración  | Pruebas de API y en servidor               | Postman                                     | Evaluar la correcta integración y respuesta de las APIs, verificando la manipulación y recuperación de datos entre el backend y la aplicación móvil. |
| Sistema  | e2e | Espresso (pruebas automatizadas)| Asegurar que las implementaciones y modificaciones recientes no introduzcan fallos en funcionalidades previamente verificadas, manteniendo la integridad y calidad del sistema. |
| Sistema  | Análisis de calidad |Análisis Estático de Código|Desarrollar y ejecutar pruebas de extremo a extremo y de integración de datos para garantizar la integridad y precisión en el manejo de datos.


### 2.5. Distribución de Esfuerzo:
El esfuerzo se distribuye enfocándose en pruebas manuales y automatizadas para validar la funcionalidad y la integración de la aplicación.

## 2.6. Reporte de experiencia y de resultados de las pruebas Sprint 1 

### Pruebas Espresso en Vinilos App

Las siguientes pruebas se realizan en el paquete `co.com.uniandes.vinilos.album.view`, utilizando la biblioteca Espresso para la automatización de pruebas de interfaz de usuario en la aplicación Vinilos.

## Pruebas en `AlbumActivityTest`

### Prueba de Visibilidad del Título del Álbum
- Verificamos que la barra de herramientas se muestre correctamente en la pantalla.

### Prueba de Visibilidad de la Lista de Álbumes
- Confirmamos que el RecyclerView que contiene la lista de álbumes esté visible.

### Prueba de Visibilidad del Campo de Búsqueda
- Aseguramos que el campo de búsqueda esté presente y visible en la actividad.

### Prueba de Acción de Búsqueda de Álbumes
- Ejecutamos una acción de clic en el botón de búsqueda.
- Ingresamos el texto "buscando" en el campo de texto de búsqueda.
- Verificamos que el título del álbum "Buscando América" se muestre en los resultados de búsqueda.

### Prueba de Visibilidad de la Portada del Álbum en Búsqueda
- Realizamos una búsqueda por el texto "buscando".
- Comprobamos que la imagen de la portada del álbum esté visible tras la búsqueda.

### Prueba de Visibilidad del Título del Álbum en Búsqueda
- Llevamos a cabo una búsqueda por el texto "buscando".
- Confirmamos que el título del álbum esté visible y que corresponda al álbum "Buscando América".

### Prueba de Visibilidad de la Descripción del Álbum en Búsqueda
- Realizamos una búsqueda con el texto "buscando".
- Aseguramos que la descripción del álbum se muestre y que indique el género "Salsa".

### Prueba de Navegación al Detalle del Álbum desde la Búsqueda
- Iniciamos una búsqueda por el texto "buscando".
- Seleccionamos la imagen de la portada del álbum para navegar a su detalle.
- Verificamos que el título "Buscando América" sea visible en la nueva vista.

## Pruebas en `AlbumDetailActivityTest`

### Prueba de Visibilidad del Detalle del Álbum
- Comprobamos que el diseño del detalle del álbum, incluido el toolbar, esté presente.

### Prueba de Visibilidad de la Imagen en Detalle del Álbum
- Verificamos que la imagen del álbum sea visible en el detalle del álbum.

### Prueba de Visibilidad del Título en Detalle del Álbum
- Aseguramos que el título del álbum "Buscando América" esté visible en el detalle.

### Prueba de Visibilidad de la Etiqueta de Género en Detalle del Álbum
- Confirmamos que la etiqueta de género muestre "Genero: Salsa" en el detalle del álbum.

### Prueba de Visibilidad de la Descripción en Detalle del Álbum
- Comprobamos que la descripción del álbum "Buscando América" esté detallada y visible en el detalle.

### Evidencias de Pruebas Expresso
     * [**Código Script/Casos de Pruebas**](https://github.com/pbuitragom/MISW-4203-Mobile/tree/v0.0.1/app/src/androidTest/java/co/com/uniandes/vinilos/album/view)
     * [Video de Ejecución de Pruebas E2E](https://www.loom.com/share/a3d1912b42f84a6f98f1e686dbcbd6ee?sid=6c91e738-afe2-4758-b4e8-ba27a88bbfc8)

Cada prueba automatizada verifica un aspecto clave de la interfaz de usuario de la aplicación para asegurar que los componentes no solo estén presentes, sino que también funcionen como se espera. Esto incluye la interacción con la aplicación, como hacer clic en los botones y escribir en los campos de texto, así como la verificación del contenido mostrado.

### 2.6.3. Gestión de defectos
Se utiliza un enfoque ágil para la gestión de defectos, con un proceso de seguimiento y resolución de issues documentado en el repositorio de GitHub:
[Repositorio de Issues](https://github.com/pbuitragom/MISW-4203-Mobile/issues?q=is%3Aissue+is%3Aopen+label%3Abug)
