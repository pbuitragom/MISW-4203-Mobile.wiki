# Estrategia de Pruebas para Sprint 1 - Aplicación Móvil "Vinilos"

## 1. Aplicación Bajo Pruebas

### 1.1. Nombre Aplicación:
Vinilos Mobile App

### 1.2. Versión:
1.0.0

### 1.3. Descripción:
La aplicación Vinilos ofrece una plataforma intuitiva que permite a los usuarios explorar y descubrir música a través de un catálogo de álbumes, promoviendo una experiencia auditiva enriquecedora.

### 1.4. Funcionalidades Core:
- Exploración de un catálogo de álbumes completo.
- Búsqueda dinámica de álbumes por nombre.
- Visualización detallada de cada álbum incluyendo información como portada, tracks y artistas.

### 1.5. Diagrama de Arquitectura:
El diagrama de arquitectura detalla la estructura de microservicios utilizados para el backend de Vinilos, ilustrando cómo los servicios se comunican entre sí y con la aplicación móvil.
[Diagrama de Arquitectura](link-al-diagrama-de-arquitectura)

### 1.6. Diagrama de Contexto:
El diagrama de contexto muestra la relación entre la aplicación móvil y su entorno externo, incluyendo puntos de integración y flujos de datos.
[Diagrama de Contexto](link-al-diagrama-de-contexto)

### 1.7. Modelo de Datos:
Define la estructura de la base de datos y las relaciones entre las entidades de álbumes, artistas y tracks.
[Modelo de Datos](link-al-modelo-de-datos)

### 1.8. Modelo de GUI:
Describe la interfaz de usuario de la aplicación móvil, incluyendo pantallas, componentes y flujos de usuario.
[Modelo de GUI](link-al-modelo-de-gui)

## 2. Contexto de la estrategia de pruebas

### 2.1. Objetivos:
Garantizar la fiabilidad y la usabilidad de la aplicación, asegurando que las funcionalidades core cumplen con las expectativas del usuario y los requisitos de negocio.

### 2.2. Duración de la iteración de pruebas:
14 días, alineados con la duración del Sprint 1 del proyecto.

### 2.3. Presupuesto de pruebas:

| Recurso               | Total de horas | Costo Por Hora (USD) | Costo Total (USD) |
|-----------------------|----------------|----------------------|-------------------|
| Desarrollador  | 40             | $80                  | $3,200            |
| Analista de Pruebas | 40             | $75                  | $3,000            |
| Automatizador de Pruebas | 40          | $70                  | $2,800            |
| Equipo de Pruebas     | 40             | $65                  | $2,600            |
| **Total**             | **160**        |                      | **$11,600**       |

### 2.3.1. Recursos Humanos:
El equipo de pruebas compuesto por un analista, un ingeniero y un automatizador, todos con experiencia en aplicaciones móviles.

### 2.3.2. Recursos Computacionales:
Disponibilidad de dispositivos Android físicos y emuladores, así como servidores para integración y despliegue continuo.

### 2.4. TNT (Técnicas, Niveles y Tipos) de pruebas:

| Nivel        | Tipo               | Técnica                    | Objetivo Relacionado                         |
|--------------|--------------------|----------------------------|----------------------------------------------|
| UI           | Funcionales        | Pruebas manuales           | Verificar la navegación y búsqueda           |
| UI           | Funcionales        | Pruebas automatizadas con | Asegurar la consistencia de la visualización de detalles |
| Integración  | API                | Pruebas automatizadas con herramientas como Postman | Confirmar la correcta integración y respuesta de la API |

### 2.5. Distribución de Esfuerzo:
El esfuerzo se distribuye enfocándose en pruebas manuales y automatizadas para validar la funcionalidad y la integración de la aplicación.

## 2.6. Reporte de experiencia y de resultados de las pruebas Semana 1

El equipo ha iniciado el ciclo de pruebas con una cobertura inicial de escenarios de uso comunes y pruebas de regresión para las funcionalidades existentes. Los resultados preliminares muestran una alta conformidad con los criterios de aceptación, con algunos defectos menores identificados y documentados para corrección.

### 2.6.3. Gestión de defectos
Se utiliza un enfoque ágil para la gestión de defectos, con un proceso de seguimiento y resolución de issues documentado en el repositorio de GitHub:
[Repositorio de Issues](https://github.com/pbuitragom/MISW-4203-Mobile/issues)
