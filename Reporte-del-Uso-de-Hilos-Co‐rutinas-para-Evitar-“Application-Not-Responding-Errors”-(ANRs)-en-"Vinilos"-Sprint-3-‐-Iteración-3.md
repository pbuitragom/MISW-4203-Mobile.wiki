
# Reporte del Uso de Hilos/Co-rutinas en la `CollectorActivity` para Evitar ANRs

## Tabla de Contenidos
- [Introducción](#introducción)
- [Estrategia de Uso de Hilos/Co-rutinas](#estrategia-de-uso-de-hilosco-rutinas)
- [Identificación de Escenarios ANR en la `CollectorActivity`](#identificación-de-escenarios-anr-en-la-collectoractivity)
- [Implementación de Co-rutinas](#implementación-de-co-rutinas)
- [Buenas Prácticas de Uso](#buenas-prácticas-de-uso)
- [Ejecución y Resultados](#ejecución-y-resultados)
- [Análisis de Rendimiento](#análisis-de-rendimiento)
- [Conclusiones](#conclusiones)
- [Referencias](#referencias)

## Introducción
Este informe documenta el uso de hilos y co-rutinas en la `CollectorActivity` de la aplicación móvil "Vinilos" para evitar errores "Application Not Responding" (ANRs). Este trabajo se realizó para mejorar el rendimiento y la experiencia del usuario mediante el uso eficiente de co-rutinas y buenas prácticas de programación para la gestión de tareas en segundo plano.

## Estrategia de Uso de Hilos/Co-rutinas

### Resumen de Cambios Realizados en los Archivos

A continuación, se presenta un resumen detallado de los cambios realizados en los archivos clave. Durante la revisión, se determinó que no se encontraron más optimizaciones posibles, debido a que los features implementados no contenían estructuras de datos complejas ni elementos gráficos como imágenes que pudieran beneficiarse de optimizaciones adicionales. Todos los componentes ya estaban en su forma más eficiente en términos de rendimiento y uso de recursos.

### 1. CollectorServiceAdapter.kt

**Original:**

- Uso de librerías tradicionales de red para solicitudes HTTP.

**Actualizado:**

- Reemplazo de las librerías tradicionales con Ktor.
- Métodos suspendidos usando `withContext(Dispatchers.IO)` para operaciones de red.
- Decodificación de respuestas a `String` utilizando `readBytes().toString(Charsets.UTF_8)`.

**Fragmentos de Código Cambiados:**

```kotlin

import android.content.Context
import io.ktor.client.HttpClient
import io.ktor.client.engine.android.Android
import io.ktor.client.request.get
import io.ktor.client.request.post
import io.ktor.client.request.url
import io.ktor.client.statement.HttpResponse
import io.ktor.client.statement.readBytes
import io.ktor.http.HttpStatusCode
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.withContext
import org.json.JSONObject

class CollectorServiceAdapter(context: Context) {

    companion object {
        private const val BASE_URL = "http://34.168.191.6/"
        private const val RESOURCE = "collectors"

        suspend fun getCollectors(): String? {
            return withContext(Dispatchers.IO) {
                try {
                    val client = HttpClient(Android)
                    val response: HttpResponse = client.get {
                        url("$BASE_URL$RESOURCE")
                    }
                    if (response.status == HttpStatusCode.OK) {
                        response.readBytes().toString(Charsets.UTF_8)
                    } else {
                        null
                    }
                } catch (e: Exception) {
                    null
                }
            }
        }

        suspend fun createCollector(path: String, body: String): JSONObject? {
            return withContext(Dispatchers.IO) {
                try {
                    val client = HttpClient(Android)
                    val response: HttpResponse = client.post {
                        url("$BASE_URL$path")
                    }
                    if (response.status == HttpStatusCode.Created) {
                        JSONObject(response.readBytes().toString(Charsets.UTF_8))
                    } else {
                        null
                    }
                } catch (e: Exception) {
                    null
                }
            }
        }

        suspend fun getCollector(collectorId: Int): String? {
            return withContext(Dispatchers.IO) {
                try {
                    val client = HttpClient(Android)
                    val response: HttpResponse = client.get {
                        url("$BASE_URL$RESOURCE/$collectorId")
                    }
                    if (response.status == HttpStatusCode.OK) {
                        response.readBytes().toString(Charsets.UTF_8)
                    } else {
                        null
                    }
                } catch (e: Exception) {
                    null
                }
            }
        }
    }
}
```

### 2. CollectorRepositoryImpl.kt

**Original:**

- Uso de MutableLiveData para almacenar y emitir datos.
- Métodos `getCollector` y `getCollectors` que utilizan Gson para parsear respuestas JSON.

**Actualizado:**

- Uso del constructor `liveData(Dispatchers.IO)` para manejar datos de forma asincrónica.
- Verificación del formato de la respuesta JSON para manejar tanto listas como objetos individuales.

**Fragmentos de Código Cambiados:**

```kotlin
package co.com.uniandes.vinilos.collector.repository

import android.content.Context
import android.util.Log
import androidx.lifecycle.LiveData
import androidx.lifecycle.liveData
import co.com.uniandes.vinilos.collector.model.Collector
import com.google.gson.Gson
import com.google.gson.reflect.TypeToken
import kotlinx.coroutines.Dispatchers

class CollectorRepositoryImpl(private val context: Context) : CollectorRepository {

    override fun getCollector(collectorId: Int): LiveData<Collector?> = liveData(Dispatchers.IO) {
        val response = CollectorServiceAdapter.getCollector(collectorId)
        val collector = response?.let {
            try {
                Gson().fromJson(it, Collector::class.java)
            } catch (e: Exception) {
                Log.e("CollectorRepositoryImpl", "Error parsing collector", e)
                null
            }
        }
        emit(collector)
    }

    override fun getCollectors(): LiveData<List<Collector>> = liveData(Dispatchers.IO) {
        val response = CollectorServiceAdapter.getCollectors()
        val gson = Gson()
        val collectorListType = object : TypeToken<List<Collector>>() {}.type
        val collectors: List<Collector> = response?.let {
            try {
                if (it.startsWith("[")) {
                    gson.fromJson(it, collectorListType)
                } else {
                    val singleCollector: Collector = gson.fromJson(it, Collector::class.java)
                    listOf(singleCollector)
                }
            } catch (e: Exception) {
                Log.e("CollectorRepositoryImpl", "Error parsing collectors", e)
                emptyList()
            }
        } ?: emptyList()
        emit(collectors)
    }

    override suspend fun save(collector: Collector): Boolean {
        val body = Gson().toJson(collector)
        return CollectorServiceAdapter.createCollector("collectors", body) != null
    }
}
```

## Identificación de Escenarios ANR en la `CollectorActivity`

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


## Referencias

- [Tutorial de Co-rutinas](https://developer.android.com/kotlin/coroutines)
- [Estructura de Caché](https://developer.android.com/topic/performance/cache)
- [Glide](https://bumptech.github.io/glide/)
- [Picasso](https://square.github.io/picasso/)
