# Sprint 1 - Iteración 1 - Desarrollo de la Aplicación Móvil "Vinilos"

En la primera iteración del desarrollo de la aplicación móvil "Vinilos" para The Software Design Company (TSDC), el equipo ha logrado avances significativos, siguiendo meticulosamente el plan trazado durante la fase de inception.

## Retrospectiva del Sprint Inception
* **Comportamiento del Equipo**: El equipo demostró una colaboración efectiva, con una distribución equitativa de tareas. Los puntos de mejora identificados en la retrospectiva se centraron en la optimización del tiempo y la mejora de la comunicación interna.
* **Coevaluación**: Se realizó una evaluación constructiva entre los miembros del equipo. Los comentarios resaltaron la necesidad de aumentar la claridad de las reuniones y reducir tiempos de duración de las sesiones, implementar estrategias para la revisión de código para prevenir posibles errores y mejorar la calidad del mismo. 

## Ceremonia de Planeación del Sprint
Definimos las tareas para las historias de usuario HU01 y HU02, y por consecuente las tareas responsables con enfoque en gestión de la arquitectura general de la aplicación, y se procede a evaluar la estrategia de pruebas a realizar. 

- **Iteración 1 - Sprint 1:**
  - [HU01](https://github.com/pbuitragom/MISW-4203-Mobile/wiki/HU01): Consultar catálogo de álbumes. [HU01 Detalle](https://github.com/pbuitragom/MISW-4203-Mobile/wiki/HU01)
  - [HU02](https://github.com/pbuitragom/MISW-4203-Mobile/wiki/HU02): Consultar la información detallada de un álbum. [HU02 Detalle](https://github.com/pbuitragom/MISW-4203-Mobile/wiki/HU02)

* Estrategias de Pruebas: Se definieron y documentaron estrategias para pruebas E2E manuales y automatizadas, con un enfoque en pruebas de interfaz de usuario mediante la herramienta escogida. Cada historia de usuario cuenta con escenarios de prueba detallados y scripts automatizados


## Desarrollo y Pruebas

### Historias de Usuario Implementadas

#### HU01: Consultar catálogo de álbumes
- Funcionalidad para navegar por el catálogo completada.
- Interfaz de usuario con lista de álbumes y búsqueda implementada.


#### HU02: Consultar la información detallada de un álbum
- Vista de detalles de álbum con información completa creada.
- Interacción con la lista de tracks y performers establecida.

* [**Video de HU Implementadas**](https://www.youtube.com/watch?v=3Q8PAjn29Ug)

### Pruebas E2E 
- Desarrollo de scripts de pruebas para cada historia de usuario.
- Ejecución exitosa de pruebas en dispositivos con Android Lollipop y superiores.
     * [**Código Script/Casos de Pruebas**](https://github.com/pbuitragom/MISW-4203-Mobile/tree/v0.0.1/app/src/androidTest/java/co/com/uniandes/vinilos/album/view)
     * [Video de Ejecución de Pruebas E2E](https://www.loom.com/share/a3d1912b42f84a6f98f1e686dbcbd6ee?sid=6c91e738-afe2-4758-b4e8-ba27a88bbfc8)


## Documentación y Configuración

### README
Instrucciones detalladas para configuración local y ejecución del proyecto actualizadas en el [README](https://github.com/pbuitragom/MISW-4203-Mobile/blob/main/README.md).

### APK
Archivo APK generado y disponible para instalación directa, consultable [**Archivo APK listo para instalar**](https://github.com/pbuitragom/MISW-4203-Mobile/releases/tag/v0.0.1).

## Diseño Arquitectónico

* Uso del patrón MVVM con documentación detallada y diagramas:
* [**Diseño arquitectónico**](https://github.com/pbuitragom/MISW-4203-Mobile/wiki/Dise%C3%B1o-Arquitect%C3%B3nico-Sprint-1-%E2%80%90-Vinilos) 
   * [**Diseño de UX/UI**](https://www.figma.com/proto/jrm7H4gss8AXtnhRC3Ar2L/Material-3-Design-Kit-(Community)?node-id=57-47160&scaling=min-zoom&page-id=11%3A1833&starting-point-node-id=57%3A47160)
      * [**Prototipo digital - Wireframe navegable**](https://www.figma.com/proto/jrm7H4gss8AXtnhRC3Ar2L/Material-3-Design-Kit-(Community)?node-id=57-47160&scaling=min-zoom&page-id=11%3A1833&starting-point-node-id=57%3A47160)
       * [**Modelo de Navegación**](https://github.com/pbuitragom/MISW-4203-Mobile/wiki/Modelo-de-Navegaci%C3%B3n)
       * [**Diagramas de Clases**](https://github.com/pbuitragom/MISW-4203-Mobile/assets/142732610/0bfa1bc0-bd0f-4b8a-a891-83191d5fa3b9)
       * [**Diagrama de Componentes**](https://github.com/pbuitragom/MISW-4203-Mobile/assets/142732610/283ba833-da26-4bdd-accd-d3fb5dc2ba28)
       * [**Diagrama de Paquetes**](https://github.com/pbuitragom/MISW-4203-Mobile/assets/142732610/8d3dcda1-7410-4927-8c8b-5da25ec87612)

## Gestión de Código y Proyecto
### Repositorio y Código Fuente
Implementación de GitFlow exitosa con integración de todas las características en la rama de desarrollo.

### Tablero de Tareas y Gestión de Issues
Actualización del [tablero](https://github.com/users/pbuitragom/projects/3) con [labels](https://github.com/users/pbuitragom/projects/3/views/1?filterQuery=milestone%3A%22Entrega+Iteraci%C3%B3n+1%22) y [milestones](https://github.com/users/pbuitragom/projects/3/views/1?filterQuery=milestone%3A%22Entrega+Iteraci%C3%B3n+1%22) para seguimiento de avances.

## Compilación y Compatibilidad

### Android Studio
Se confirma de que el proyecto se compila y ejecuta sin errores en Android Studio.

* [**Video de Compilación del Proyecto**](https://www.youtube.com/watch?v=3Q8PAjn29Ug)
