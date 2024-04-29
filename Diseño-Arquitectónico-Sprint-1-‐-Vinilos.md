# Diseño Arquitectónico Sprint 1 - Vinilos 

# [Diseño de UX/UI](https://www.figma.com/proto/jrm7H4gss8AXtnhRC3Ar2L/Material-3-Design-Kit-(Community)?node-id=57-47160&scaling=min-zoom&page-id=11%3A1833&starting-point-node-id=57%3A47160)
   * [Prototipo digital - Wireframe navegable](https://www.figma.com/proto/jrm7H4gss8AXtnhRC3Ar2L/Material-3-Design-Kit-(Community)?node-id=57-47160&scaling=min-zoom&page-id=11%3A1833&starting-point-node-id=57%3A47160)
   * [Modelo de Navegación](https://github.com/pbuitragom/MISW-4203-Mobile/wiki/Modelo-de-Navegaci%C3%B3n)


# Diagrama de Clases de la Aplicación Vinilos

La aplicación Vinilos se gestiona la arquitectura en torno a varios componentes clave que definen su lógica de negocio y gestión de datos. 

* ![**Diagramas de Clases**](https://github.com/pbuitragom/MISW-4203-Mobile/assets/142732610/0bfa1bc0-bd0f-4b8a-a891-83191d5fa3b9)
* [**Diagramas de Clases**](https://github.com/pbuitragom/MISW-4203-Mobile/assets/142732610/0bfa1bc0-bd0f-4b8a-a891-83191d5fa3b9)

## Clases Principales
### Clase Comment
- **Atributos**:
  - `id`: int
  - `description`: varchar
  - `rating`: int
  - `albumId`: int
  - `collectorId`: int
- **Métodos**:
  - `addRating(rating: int)`: Método para añadir una calificación al comentario.
  - `updateDescription(description: String)`: Método para actualizar la descripción de un comentario.

### Clase Collector_Album
- **Atributos**:
  - `id`: int
  - `price`: int
  - `status`: collector_album_status_enum
  - `albumId`: int
  - `collectorId`: int
- **Métodos**:
  - `changeStatus(status: collector_album_status_enum)`: Método para cambiar el estado de un álbum dentro de la colección de un coleccionista.

### Clase Album
- **Atributos**:
  - `id`: int
  - `name`: varchar
  - `cover`: varchar
  - `releaseDate`: timestamp
  - `description`: varchar
  - `genre`: album_genre_enum
  - `recordLabel`: album_recordLabel_enum
- **Métodos**:
  - `getAlbumDetails()`: Método para obtener los detalles de un álbum.
  - `addComment(comment: Comment)`: Método para añadir un comentario al álbum.

### Clase Performer
- **Atributos**:
  - `id`: int
  - `name`: varchar
  - `image`: varchar
  - `description`: varchar
  - `birthDate`: timestamp
  - `creationDate`: timestamp
  - `type`: varchar
  - `bandId`: int
- **Métodos**:
  - `releaseAlbum(album: Album)`: Método para que un artista lance un nuevo álbum.

### Clase Track
- **Atributos**:
  - `id`: int
  - `name`: varchar
  - `duration`: varchar
  - `albumId`: int
- **Métodos**:
  - `play()`: Método para reproducir la pista de música.

### Clase Collector
- **Atributos**:
  - `id`: int
  - `name`: varchar
  - `telephone`: varchar
  - `email`: varchar
- **Métodos**:
  - `addAlbum(album: Album)`: Método para añadir un álbum a la colección.
  - `addComment(comment: Comment)`: Método para añadir un comentario en representación de un coleccionista.

### Clase Prize
- **Atributos**:
  - `id`: int
  - `organization`: varchar
  - `name`: varchar
  - `description`: varchar
- **Métodos**:
  - `awardPrize(performer: Performer)`: Método para otorgar un premio a un artista.

## Relaciones entre Clases

- **Comment ↔ Album**: Un comentario está asociado directamente con un álbum.
- **Collector_Album ↔ Collector**: Una relación que describe los álbumes que posee un coleccionista.
- **Collector_Album ↔ Album**: Esta relación vincula los álbumes con los coleccionistas que los han adquirido.
- **Album ↔ Performer**: Un álbum está vinculado con el artista o banda que lo ha producido.
- **Performer ↔ Prize**: Un artista o banda puede estar asociado con uno o más premios.



# Arquitectura de Componentes para la Aplicación Vinilos

La arquitectura de la aplicación Vinilos se organizó en varios componentes distribuidos en categorías que siguen el patrón Modelo-Vista-ViewModel (MVVM). A continuación, se detallan la estructura y las responsabilidades de cada componente:

* ![**Diagrama de Componentes**](https://github.com/pbuitragom/MISW-4203-Mobile/assets/142732610/283ba833-da26-4bdd-accd-d3fb5dc2ba28)
## Vista (View)
* [**Diagrama de Componentes**](https://github.com/pbuitragom/MISW-4203-Mobile/assets/142732610/283ba833-da26-4bdd-accd-d3fb5dc2ba28)

## Vista (View)

### Actividades (Activities)
- **AlbumActivity**: Presenta la lista de álbumes y gestiona las interacciones del usuario.
- **CollectorActivity**: Muestra la información de coleccionistas y maneja las acciones relacionadas.
- **PerformerActivity**: Despliega los perfiles de los artistas permitiendo la navegación por sus detalles.
- **TrackActivity**: Exhibe pistas de música con opciones para explorar detalles.
- **PrizeActivity**: Visualiza los premios asociados a artistas o álbumes.
- **CommentActivity**: Facilita la visualización y adición de comentarios a los álbumes.

### Adaptadores (Adapters)
- **AlbumAdapter / CollectorAdapter / PerformerAdapter / TrackAdapter / PrizeAdapter / CommentAdapter**: Conectan los datos con la representación visual en la interfaz de usuario.

## Modelos de Vista (ViewModels)
- **AlbumViewModel / CollectorViewModel / PerformerViewModel / TrackViewModel / PrizeViewModel / CommentViewModel**: Administran el estado y la lógica de presentación para sus respectivas secciones de la aplicación.

## Modelo (Model)

### Entidades
- **Album / Collector / Performer / Prize / Comment**: Representan las estructuras de datos claves de la aplicación.

### Repositorios
- **AlbumRepository / CollectorRepository / PerformerRepository / TrackRepository / PrizeRepository / CommentRepository**: Abstraen las operaciones de acceso a datos y proporcionan una interfaz para el acceso a datos persistentes.

## Servicios y Adaptadores de Servicio
- **AlbumService / CollectorService / PerformerService / TrackService / PrizeService / CommentService**: Encargados de la lógica de negocio y la integración con fuentes de datos.
- **AlbumServiceAdapter / CollectorServiceAdapter / PerformerServiceAdapter / TrackServiceAdapter / PrizeServiceAdapter / CommentServiceAdapter**: Facilitan la comunicación con las APIs y servicios externos.

## Acceso a Datos (DAOs)
- **AlbumDao / CollectorDao / PerformerDao / TrackDao / PrizeDao / CommentDao**: Interfaces para comunicación con la base de datos SQLite.

### Base de Datos
- **Database**: Componente central de manejo de operaciones y conexiones de base de datos.

## API REST
- **AlbumAPI / CollectorAPI / PerformerAPI / TrackAPI / PrizeAPI / CommentAPI**: Definen los puntos de conexión con servicios web externos para realizar operaciones remotas.


# Arquitectura de Paquetes de la Aplicación Vinilos

La estructura de paquetes de la aplicación Vinilos sigue un enfoque modular basado en el patrón de diseño MVVM (Modelo-Vista-ViewModel). Cada paquete encapsula una parte específica de la funcionalidad de la aplicación y se detalla a continuación:


* ![**Diagrama de Paquetes**](https://github.com/pbuitragom/MISW-4203-Mobile/assets/142732610/8d3dcda1-7410-4927-8c8b-5da25ec87612)
* [**Diagrama de Paquetes**](https://github.com/pbuitragom/MISW-4203-Mobile/assets/142732610/8d3dcda1-7410-4927-8c8b-5da25ec87612)

## Paquete View
Este paquete alberga todos los componentes relacionados con la interfaz de usuario de la aplicación.

### Package Activities
Contiene las actividades (`Activities`) que representan las pantallas de la aplicación:
- **AlbumActivity**: Interfaz para mostrar la colección de álbumes.
- **CollectorActivity**: Pantalla para visualizar la información del coleccionista.
- **PerformerActivity**: Vista para los detalles del artista.
- **TrackActivity**: Pantalla de detalles de las pistas de música.
- **PrizeActivity**: Presenta los premios obtenidos.
- **CommentActivity**: Para la visualización y gestión de comentarios.

### Package Adapters
Incluye los adaptadores (`Adapters`) que enlazan los datos a los componentes de UI como listas o recicladores:
- **AlbumViewAdapter**
- **CollectorViewAdapter**
- **PerformerViewAdapter**
- **TrackViewAdapter**
- **PrizeViewAdapter**
- **CommentViewAdapter**

## Paquete ViewModels
Este paquete contiene los `ViewModels`, que sirven como intermediarios entre la vista y el modelo, manejando la lógica de negocio y la presentación de datos:
- **AlbumViewModel**
- **CollectorViewModel**
- **PerformerViewModel**
- **TrackViewModel**
- **PrizeViewModel**
- **CommentViewModel**

## Paquete Model
Agrupa las entidades y lógica de acceso a datos.

### Package Entities
Define las entidades de dominio:
- **Album**
- **Collector**
- **Performer**
- **Prize**
- **Comment**

### Package Repository
Contiene los repositorios que abstraen las operaciones de acceso a los datos de las entidades:
- **AlbumRepository**
- **CollectorRepository**
- **PerformerRepository**
- **TrackRepository**
- **PrizeRepository**
- **CommentRepository**

### Package ServiceAdapter
Agrupa los adaptadores de servicio que median entre la aplicación y las APIs externas:
- **AlbumServiceAdapter**
- **CollectorServiceAdapter**
- **PerformerServiceAdapter**
- **TrackServiceAdapter**
- **PrizeServiceAdapter**
- **CommentServiceAdapter**



### Package Service
Incluye servicios que proporcionan la lógica para operaciones de negocio:
- **AlbumService**
- **CollectorService**
- **PerformerService**
- **TrackService**
- **PrizeService**
- **CommentService**

### Package DAOs
Contiene los Objetos de Acceso a Datos (`DAOs`) para interactuar con la base de datos local:
- **AlbumDao**
- **CollectorDao**
- **PerformerDao**
- **TrackDao**
- **PrizeDao**
- **CommentDao**

### Package DB
Engloba la base de datos de la aplicación, como SQLite:
- **Database**

## Paquete API REST
Este paquete define las interfaces para comunicarse con los servicios REST externos:
- **AlbumAPI**
- **CollectorAPI**
- **PerformerAPI**
- **TrackAPI**
- **PrizeAPI**
- **CommentAPI**

Cada paquete y subpaquete de la aplicación Vinilos se construyó con el objetivo de mantener una separación clara de responsabilidades y promover un mantenimiento y una escalabilidad eficaces. Los `Adapters` vinculan la vista con los modelos, los `ViewModels` procesan la información que será mostrada, y los paquetes `Model`, `Service`, y `API REST` manejan la recuperación, persistencia y manipulación de los datos.

