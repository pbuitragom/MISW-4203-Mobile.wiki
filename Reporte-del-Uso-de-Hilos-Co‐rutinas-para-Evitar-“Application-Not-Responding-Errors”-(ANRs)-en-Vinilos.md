# Reporte del Uso de Hilos/Co-rutinas para Evitar “Application Not Responding Errors” (ANRs) en Vinilos

## Tabla de Contenidos
1. [Introducción](#introducción)
2. [Estrategia de Uso de Hilos/Co-rutinas](#estrategia-de-uso-de-hilosco-rutinas)
    - [Identificación de Escenarios ANR en Vinilos](#identificación-de-escenarios-anr-en-vinilos)
    - [Implementación de Co-rutinas](#implementación-de-co-rutinas)
    - [Buenas Prácticas de Uso](#buenas-prácticas-de-uso)
3. [Ejecución y Resultados](#ejecución-y-resultados)
    - [Análisis de Rendimiento](#análisis-de-rendimiento)
    - [Implementación de Caché](#implementación-de-caché)
4. [Conclusiones](#conclusiones)
5. [Referencias](#referencias)

## Introducción
En este informe se documenta el uso de hilos y co-rutinas en la aplicación móvil "Vinilos" con el propósito de evitar errores "Application Not Responding" (ANRs). Este trabajo se realizó para mejorar el rendimiento y la experiencia del usuario mediante el uso eficiente de estructuras de caché, herramientas de optimización de memoria y buenas prácticas de programación para la gestión de tareas en segundo plano.

## Estrategia de Uso de Hilos/Co-rutinas

### Resumen de Cambios Realizados en los Archivos

A continuación, se presenta un resumen detallado de los cambios realizados en los cuatro archivos, comparando los fragmentos de código originales con los actualizados para cada archivo.

---

### 1. `AlbumServiceAdapter.kt`

**Original:**

- Uso de `Volley` para solicitudes HTTP.
- Métodos estáticos `getAlbums`, `createAlbum`, `getAlbum` que aceptan `Response.Listener` y `Response.ErrorListener`.

**Actualizado:**

- Reemplazo de `Volley` con `Ktor`.
- Métodos suspendidos usando `withContext(Dispatchers.IO)` para operaciones de red.
- Decodificación de respuestas a `String` utilizando `readBytes().toString(Charsets.UTF_8)`.

#### Fragmentos de Código Cambiados:

![image](https://github.com/pbuitragom/MISW-4203-Mobile/assets/22087913/59191b06-315d-49e3-9417-ae3b9fb9b9b4)

---

### 2. `AlbumRepositoryImpl.kt`

**Original:**

- Uso de `MutableLiveData` para almacenar y emitir datos.
- Métodos `getAlbum` y `getAlbums` que utilizan `Gson` para parsear respuestas JSON.

**Actualizado:**

- Uso del constructor `liveData(Dispatchers.IO)` para manejar datos de forma asincrónica.
- Verificación del formato de la respuesta JSON para manejar tanto listas como objetos individuales.

#### Fragmentos de Código Cambiados:

![image](https://github.com/pbuitragom/MISW-4203-Mobile/assets/22087913/6d5d9312-d703-478c-bfc5-c2a24b78d9e5)

---

### 3. `PerformerServiceAdapter.kt`

**Original:**

- Uso de `Volley` para solicitudes HTTP.
- Métodos `getPerformers`, `createPerformer`, `getPerformer` que aceptan `Response.Listener` y `Response.ErrorListener`.

**Actualizado:**

- Reemplazo de `Volley` con `Ktor`.
- Métodos suspendidos usando `withContext(Dispatchers.IO)` para operaciones de red.
- Decodificación de respuestas a `String` utilizando `readBytes().toString(Charsets.UTF_8)`.

#### Fragmentos de Código Cambiados:

![image](https://github.com/pbuitragom/MISW-4203-Mobile/assets/22087913/9c4c2915-1ad0-4dfb-a986-337a1c9d34f3)
![image](https://github.com/pbuitragom/MISW-4203-Mobile/assets/22087913/870cea59-734d-438c-90a9-968695295359)

---

### 4. `PerformerRepositoryImpl.kt`

**Original:**

- Uso de `MutableLiveData` para almacenar y emitir datos.
- Métodos `getPerformer` y `getPerformers` que utilizan `Gson` para parsear respuestas JSON.

**Actualizado:**

- Uso del constructor `liveData(Dispatchers.IO)` para manejar datos de forma asincrónica.
- Verificación del formato de la respuesta JSON para manejar tanto listas como objetos individuales.

#### Fragmentos de Código Cambiados:

![image](https://github.com/pbuitragom/MISW-4203-Mobile/assets/22087913/737c268d-9db5-4624-bad7-42b49d2737e1)

## Referencias
1. [Tutorial de Co-rutinas](https://thesoftwaredesignlab.github.io/SE4MACodelabs/coroutines-kotlin/index.html#0)
2. [Estructura de Caché](https://thesoftwaredesignlab.github.io/SE4MACodelabs/cache-structures-kotlin/index.html#0)

---
