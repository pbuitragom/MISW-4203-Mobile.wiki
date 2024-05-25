# Reporte de Microoptimizaciones para la Aplicación "Vinilos" Sprint 3

# Reporte de Microoptimizaciones para la Aplicación "Vinilos"

## Tabla de Contenidos
1. [Introducción](#introducción)
2. [Estrategia de Optimización](#estrategia-de-optimización)
    - [Adopción del Patrón MVVM](#adopción-del-patrón-mvvm)
    - [Reducción de Errores "Application Not Responding" (ANR)](#reducción-de-errores-application-not-responding-anr)
    - [Implementación de Microoptimizaciones](#implementación-de-microoptimizaciones)
    - [Mejoras en la Gestión de Memoria](#mejoras-en-la-gestión-de-memoria)
3. [Estructura de Código](#estructura-de-código)
    - [AlbumListener](#albumlistener)
    - [PerformerListener](#performerlistener)
    - [VinilosActivityBase](#vinilosactivitybase)
4. [Evidencias de Rendimiento](#evidencias-de-rendimiento)
5. [Referencias](#referencias)

## Introducción

El desarrollo de la aplicación móvil "Vinilos" ha pasado por varias etapas de optimización enfocadas en mejorar la experiencia de usuario y asegurar un uso eficiente de los recursos del sistema. Este informe detalla cómo la adopción de patrones arquitectónicos como MVVM y la implementación de técnicas de microoptimizaciones han resultado en un rendimiento optimizado, minimizando los errores "Application Not Responding" (ANR) y el uso excesivo de memoria.

## Estrategia de Optimización

### Adopción del Patrón MVVM

La arquitectura MVVM (Modelo-Vista-ViewModel) fue implementada para establecer una separación clara entre la lógica de negocio y la presentación de datos. Esto permitió el uso de repositorios independientes y simplificó la reutilización de componentes. Las características clave incluyen:

- **Modelo**: Las clases `Album` y `Performer` definen modelos de datos serializables que representan los datos recuperados desde la API.
- **Vista**: Actividades como `AlbumActivity` y `PerformerActivity` manejan las interacciones con el usuario y se integran con los ViewModels.
- **ViewModel**: `AlbumViewModel` y `PerformerViewModel` se comunican con los repositorios para obtener los datos necesarios y garantizar que la interfaz de usuario no se congele durante las operaciones en segundo plano.

### Reducción de Errores "Application Not Responding" (ANR)

Los errores ANR (Application Not Responding) se producen cuando operaciones pesadas bloquean el hilo principal. Para reducirlos, seguimos las siguientes estrategias:

- **Corutinas de Kotlin**: Se adoptaron corutinas para realizar llamadas a la red y consultas a la base de datos en hilos secundarios, lo que permitió que el hilo principal permanezca receptivo.
- **ExecutorService**: Un `ExecutorService` maneja múltiples hilos secundarios para ejecutar tareas en paralelo, reduciendo la latencia en la respuesta de la aplicación.

### Implementación de Microoptimizaciones

Al seguir las recomendaciones del tutorial de microoptimizaciones, se aplicaron mejoras detalladas en el código:

1. **Colecciones Inmutables**: Se reemplazaron colecciones mutables con colecciones inmutables siempre que fue posible para reducir la concurrencia insegura.
2. **Carga Perezosa**: Los datos se cargan solo cuando son necesarios, eliminando cálculos y consultas innecesarias.
3. **StringBuilder**: El uso de `StringBuilder` en lugar de concatenación directa mejora la eficiencia en la manipulación de cadenas.

### Mejoras en la Gestión de Memoria

La gestión optimizada de memoria y almacenamiento local fue lograda con las siguientes técnicas:

- **Room Database**: Se implementó la base de datos Room para guardar y recuperar datos localmente con consultas SQL optimizadas.
- **Caching**: Se almacenaron en caché datos de acceso frecuente para minimizar las llamadas a la red.
- **Pooling de Objetos**: El reuso de objetos minimiza las asignaciones innecesarias y el uso de memoria.

## Estructura de Código

### AlbumListener
```kotlin
package co.com.uniandes.vinilos

import co.com.uniandes.vinilos.album.model.Album

interface AlbumListener {
    fun openDetailAlbum(albumId: Int)
}
```

### VinilosActivityBase
```kotlin
package co.com.uniandes.vinilos

import android.content.Intent
import android.view.Menu
import android.view.MenuItem
import androidx.appcompat.app.AppCompatActivity
import co.com.uniandes.vinilos.album.view.AlbumActivity
import co.com.uniandes.vinilos.performer.view.PerformerActivity

abstract class VinilosActivityBase : AppCompatActivity(){

    fun showError(message: String) {
        // Implementación para mostrar errores (por ejemplo, Toast o Snackbar)
    }

    override fun onCreateOptionsMenu(menu: Menu): Boolean {
        // Infla el menú principal
        menuInflater.inflate(R.menu.main_menu, menu)
        return true
    }

    override fun onOptionsItemSelected(item: MenuItem): Boolean {
        return when (item.itemId) {
            R.id.nav_albums -> {
                val intent = Intent(this, AlbumActivity::class.java)
                startActivity(intent)
                true
            }
            R.id.nav_performers -> {
                val intent = Intent(this, PerformerActivity::class.java)
                startActivity(intent)
                true
            }
            else -> super.onOptionsItemSelected(item)
        }
    }
}

```


## Evidencias de Rendimiento

### Profiling

Realizamos un perfilado exhaustivo de la aplicación. Identificamos problemas como consultas ineficientes en la base de datos y procesos que bloqueaban el hilo principal. Estos problemas fueron corregidos para mejorar el rendimiento general de la aplicación.

* [**Reporte de Profiling**](https://github.com/pbuitragom/MISW-4203-Mobile/wiki/Informe-Final-de-An%C3%A1lisis-de-Desempe%C3%B1o-%E2%80%90-Sprint-3-%E2%80%90-Iteraci%C3%B3n-3-en-%22Vinilos%22)

### Manejo de Hilos y Corrutinas

Para evitar errores ANR, implementamos las siguientes técnicas:

- **Co-rutinas de Kotlin:** Delegamos procesos pesados al hilo IO utilizando `Dispatchers.IO`, asegurando que las operaciones intensivas no bloqueen el hilo principal.
- **Estrategias de Caching:** Implementamos estructuras de caché para evitar llamadas duplicadas a la red, agilizando el rendimiento de las vistas.

* [**Reporte del Uso de Hilos Co‐rutinas**](https://github.com/pbuitragom/MISW-4203-Mobile/wiki/Reporte-del-Uso-de-Hilos-Co%E2%80%90rutinas-para-Evitar-%E2%80%9CApplication-Not-Responding-Errors%E2%80%9D-(ANRs)-en-%22Vinilos%22-Sprint-3-%E2%80%90-Iteraci%C3%B3n-3)

### Pruebas de Desempeño y Reconocimiento 

Realizamos pruebas de desempeño utilizando las siguientes herramientas:

- **Firebase Test Lab:** Evaluamos la estabilidad de la aplicación en diferentes dispositivos, asegurando una experiencia de usuario consistente y sin fallos. Realizamos pruebas de reconocimiento automatizadas para identificar y corregir posibles fallos en la interfaz de usuario y la lógica de la aplicación.
* [**Reporte de Análisis de Desempeño**](https://github.com/pbuitragom/MISW-4203-Mobile/wiki/Informe-Final-de-An%C3%A1lisis-de-Desempe%C3%B1o-%E2%80%90-Sprint-3-%E2%80%90-Iteraci%C3%B3n-3-en-%22Vinilos%22)

### Reporte de Accesibilidad con Firebase

Utilizamos Firebase para generar un reporte de accesibilidad, identificando áreas de mejora en la accesibilidad de la aplicación. Implementamos correcciones basadas en este reporte para asegurar que nuestra aplicación sea accesible para todos los usuarios.
* [**Reporte de Accesibilidad**](https://github.com/pbuitragom/MISW-4203-Mobile/wiki/Reporte-de-Accesibilidad-en-%22Vinilos%22-Sprint-3-%E2%80%90-Iteraci%C3%B3n-3)

## Evidencias de Pruebas Espresso:
* [**Código Script/Casos de Pruebas**](https://github.com/pbuitragom/MISW-4203-Mobile/tree/main/app/src/androidTest/java/co/com/uniandes/vinilos/collector/view)
* [**Video de Ejecución de Pruebas E2E**](https://www.loom.com/share/f266c8968f8c4838b94c04a1c5507560?sid=155d4baf-e7c6-4345-b220-b74806d67085)