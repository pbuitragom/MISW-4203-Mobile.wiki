# Reporte del Uso de Hilos/Co-rutinas para Evitar “Application Not Responding Errors” (ANRs) en "Vinilos" Sprint 3 - Iteración 3


# Reporte del Uso de Hilos/Co-rutinas para Evitar “Application Not Responding Errors” (ANRs) en "Vinilos" Sprint 3 - Iteración 3

## Tabla de Contenidos

- [Introducción](#introducción)
- [Estrategia de Uso de Hilos/Co-rutinas](#estrategia-de-uso-de-hilosco-rutinas)
- [Identificación de Escenarios ANR en Vinilos](#identificación-de-escenarios-anr-en-vinilos)
- [Implementación de Co-rutinas](#implementación-de-co-rutinas)
- [Buenas Prácticas de Uso](#buenas-prácticas-de-uso)
- [Ejecución y Resultados](#ejecución-y-resultados)
- [Análisis de Rendimiento](#análisis-de-rendimiento)
- [Implementación de Caché](#implementación-de-caché)
- [Conclusiones](#conclusiones)
- [Referencias](#referencias)

## Introducción

En este informe se documenta el uso de hilos y co-rutinas en la aplicación móvil "Vinilos" con el propósito de evitar errores "Application Not Responding" (ANRs). Este trabajo se realizó para mejorar el rendimiento y la experiencia del usuario mediante el uso eficiente de estructuras de caché, herramientas de optimización de memoria y buenas prácticas de programación para la gestión de tareas en segundo plano.

## Estrategia de Uso de Hilos/Co-rutinas

### Resumen de Cambios Realizados en los Archivos

A continuación, se presenta un resumen detallado de los cambios realizados en los archivos clave, comparando los fragmentos de código originales con los actualizados para cada archivo.

### 1. AlbumServiceAdapter.kt

**Original:**

- Uso de Volley para solicitudes HTTP.
- Métodos estáticos getAlbums, createAlbum, getAlbum que aceptan `Response.Listener` y `Response.ErrorListener`.

**Actualizado:**

- Reemplazo de Volley con Ktor.
- Métodos suspendidos usando `withContext(Dispatchers.IO)` para operaciones de red.
- Decodificación de respuestas a `String` utilizando `readBytes().toString(Charsets.UTF_8)`.

**Fragmentos de Código Cambiados:**

```kotlin
// Original
val client = Volley.newRequestQueue(context)
val request = StringRequest(Request.Method.GET, url, Response.Listener { response ->
    // Parse response
}, Response.ErrorListener { error ->
    // Handle error
})

// Actualizado
val client = HttpClient(Android)
val response: HttpResponse = client.get {
    url("$BASE_URL$RESOURCE")
}
if (response.status == HttpStatusCode.OK) {
    response.readBytes().toString(Charsets.UTF_8)
}
```


###2. AlbumRepositoryImpl.kt
* Original:

* Uso de MutableLiveData para almacenar y emitir datos.
Métodos getAlbum y getAlbums que utilizan Gson para parsear respuestas JSON.
Actualizado:

* Uso del constructor liveData(Dispatchers.IO) para manejar datos de forma asincrónica.
Verificación del formato de la respuesta JSON para manejar tanto listas como objetos individuales.

* Fragmentos de Código Cambiados:
```kotlin
// Original
val liveData = MutableLiveData<Album>()
// Fetch data

// Actualizado
override fun getAlbum(albumId: Int): LiveData<Album?> = liveData(Dispatchers.IO) {
    val response = AlbumServiceAdapter.getAlbum(albumId)
    val album = response?.let {
        Gson().fromJson(it, Album::class.java)
    }
    emit(album)
}
```
### 3. PerformerServiceAdapter.kt

* Original:

  * Uso de Volley para solicitudes HTTP.
  * Métodos getPerformers, createPerformer, getPerformer que aceptan Response.Listener y Response.ErrorListener.


*Actualizado:

  * Reemplazo de Volley con Ktor.
  * Métodos suspendidos usando withContext(Dispatchers.IO) para operaciones de red.
  * Decodificación de respuestas a String utilizando readBytes().toString(Charsets.UTF_8).

* Fragmentos de Código Cambiados:

```kotlin

// Original
val client = Volley.newRequestQueue(context)
val request = StringRequest(Request.Method.GET, url, Response.Listener { response ->
    // Parse response
}, Response.ErrorListener { error ->
    // Handle error
})

// Actualizado
val client = HttpClient(Android)
val response: HttpResponse = client.get {
    url("$BASE_URL$RESOURCE")
}
if (response.status == HttpStatusCode.OK) {
    response.readBytes().toString(Charsets.UTF_8)
}
```

### 4. PerformerRepositoryImpl.kt

* Original:

  * Uso de MutableLiveData para almacenar y emitir datos.
  * Métodos getPerformer y getPerformers que utilizan Gson para parsear respuestas JSON.

* Actualizado:
  * Uso del constructor liveData(Dispatchers.IO) para manejar datos de forma asincrónica.
  * Verificación del formato de la respuesta JSON para manejar tanto listas como objetos individuales.

* Fragmentos de Código Cambiados:
```kotlin
// Original
val liveData = MutableLiveData<Performer>()
// Fetch data

// Actualizado
override fun getPerformer(id: Int): LiveData<Performer?> = liveData(Dispatchers.IO) {
    val response = PerformerServiceAdapter.getPerformer(id)
    val performer = response?.let {
        Gson().fromJson(it, Performer::class.java)
    }
    emit(performer)
}

```
## Identificación de Escenarios ANR en Vinilos

Durante el desarrollo de la aplicación, identificamos varios escenarios que podían causar ANRs:

- Operaciones de red largas en el hilo principal.
- Procesamiento intensivo de datos en el hilo principal.
- Carga de imágenes de alta resolución sin optimización.

## Implementación de Co-rutinas

Para mitigar estos problemas, implementamos co-rutinas de Kotlin de la siguiente manera:

- **Delegación de Operaciones Pesadas:** Utilizamos `Dispatchers.IO` para delegar operaciones de red y procesamiento intensivo fuera del hilo principal.
- **Estructuras de Caché:** Implementamos caché para almacenar datos localmente y reducir la necesidad de llamadas repetidas a la red.

## Buenas Prácticas de Uso

Adoptamos varias buenas prácticas para el uso de co-rutinas y hilos:

- **Uso de `withContext`:** Para asegurar que las operaciones de I/O se ejecuten en el contexto adecuado.
- **Evitación de Bloqueos:** Aseguramos que las operaciones largas no bloqueen el hilo principal.
- **Optimización de Carga de Imágenes:** Utilizamos Glide y Picasso para manejar eficientemente la carga de imágenes.

## Ejecución y Resultados

### Análisis de Rendimiento

Realizamos un análisis de rendimiento exhaustivo utilizando herramientas de perfilado de Android. Identificamos y corregimos problemas como consultas ineficientes y procesos que bloqueaban el hilo principal.

### Implementación de Caché

Implementamos caché local para almacenar datos y reducir las llamadas a la red. Esto mejoró significativamente el tiempo de respuesta y la experiencia del usuario.

## Conclusiones

El uso de co-rutinas y la implementación de técnicas de optimización han mejorado significativamente el rendimiento de la aplicación Vinilos. Hemos reducido los errores ANR y mejorado la experiencia del usuario, asegurando que la aplicación sea más rápida y eficiente.

## Referencias

- [Tutorial de Co-rutinas](https://developer.android.com/kotlin/coroutines)
- [Estructura de Caché](https://developer.android.com/topic/performance/cache)
- [Glide](https://bumptech.github.io/glide/)
- [Picasso](https://square.github.io/picasso/)

