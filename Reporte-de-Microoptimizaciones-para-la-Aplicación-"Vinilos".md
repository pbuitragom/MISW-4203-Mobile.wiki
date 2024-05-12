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

### PerformerListener
```kotlin
package co.com.uniandes.vinilos

import co.com.uniandes.vinilos.performer.model.Performer

interface PerformerListener {
    fun openDetailPerformer(id: Int)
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

## Microoptimizaciones sobre AlbumActivity

1. **Simplificación de `setupRecyclerView`**:
    - Uso de `apply` para agrupar configuraciones de `RecyclerView` y `viewAdapter`.

![image](https://github.com/pbuitragom/MISW-4203-Mobile/assets/22087913/807a7afd-a871-4f07-b4a2-1e476a9c6ee6)

    
2. **Uso de `apply` en `setupSearchView`**:
    - Agrupa la configuración del `SearchView` y sus listeners en un solo bloque `apply`.

![image](https://github.com/pbuitragom/MISW-4203-Mobile/assets/22087913/530fbe67-8710-401d-966a-5f93d4319902)

    
3. **Optimización de `observeViewModel`**:
    - Uso de `with(viewModel)` para agrupar las observaciones de `LiveData`, mejorando la claridad.
    - Simplificación del chequeo de `isNetworkErrorShown.value` para evitar el uso de `!!`.

![image](https://github.com/pbuitragom/MISW-4203-Mobile/assets/22087913/60b7ffcc-2cfe-4b00-8c36-2f9be13c48d6)

    
4. **Uso de `apply` en `openDetailAlbum`**:
    - Simplifica la creación y configuración del `Intent` utilizando `apply`.

![image](https://github.com/pbuitragom/MISW-4203-Mobile/assets/22087913/f1ea91ec-b9d4-4d36-94c4-a3fa86870953)

### Evidencias de Ejecución de Micro optimizaciones 

- Uso de memoria antes de la optimización en la view.

![image](https://github.com/pbuitragom/MISW-4203-Mobile/assets/22087913/da1a99a8-6f54-470b-9aff-82faf4305e31)

- Uso de memoria después de la optimización en la view.

![image](https://github.com/pbuitragom/MISW-4203-Mobile/assets/22087913/60819bbd-f21b-4df4-859e-00ad823bf1a8)


## Microoptimizaciones sobre AlbumDetailActivity

1. **Uso de `with` en `setupUI`**:
    - Agrupa las configuraciones de la interfaz de usuario, reduciendo llamadas repetidas a `binding`.

![image](https://github.com/pbuitragom/MISW-4203-Mobile/assets/22087913/dae64a04-b2ac-49ae-8ef4-ec2d901642af)
![image](https://github.com/pbuitragom/MISW-4203-Mobile/assets/22087913/d91388ce-5a22-4908-a374-89eb2d3068be)

2. **Simplificación de `updateUI`**:
    - Uso de `with(binding)` para agrupar actualizaciones de la UI y reducir el acceso repetido a `binding`.

![image](https://github.com/pbuitragom/MISW-4203-Mobile/assets/22087913/9c28a948-6951-44ce-8d19-22d2482384af)


3. **Separación de Lógica de Inicialización**:
    - Separación de la lógica de configuración de la UI (`setupUI`), inicialización del ViewModel (`initializeViewModel`) y observación del ViewModel (`observeViewModel`).

![image](https://github.com/pbuitragom/MISW-4203-Mobile/assets/22087913/df79e4c9-cb92-40c6-9439-5a5014179c62)

- uso de memoria antes de la optimización en la activity

![image](https://github.com/pbuitragom/MISW-4203-Mobile/assets/22087913/c8a7e7a7-4ca5-4d9c-84e6-2fac0e8893c3)


- uso de memoria despues de la optimización en la activity

![image](https://github.com/pbuitragom/MISW-4203-Mobile/assets/22087913/cddf5608-f520-405a-a91d-cf095ce7a792)


## Microoptimizaciones sobre PerformerActivity

1. Uso de with en observeViewModel:

    - Agrupa las llamadas a viewModel para mejorar la eficiencia.

![image](https://github.com/pbuitragom/MISW-4203-Mobile/assets/22087913/07603ed1-70d2-4ca8-a352-b3c270aaa09c)


2. Uso de apply en setupRecyclerView

    - Agrupa la configuración del RecyclerView para reducir llamadas repetitivas a findViewById y viewAdapter.

![image](https://github.com/pbuitragom/MISW-4203-Mobile/assets/22087913/d09ce1f1-a94c-47c8-978e-25d2ff29fb35)

3. Uso de apply en setupSearchView:

    - Agrupa la configuración del SearchView para reducir llamadas repetitivas.

![image](https://github.com/pbuitragom/MISW-4203-Mobile/assets/22087913/2136bcf3-8015-47be-ad2b-cef08bc5a496)

4. Conversión a MutableList:

    - Se elimina la conversión innecesaria de la lista de álbumes a MutableList en observeViewModel.

![image](https://github.com/pbuitragom/MISW-4203-Mobile/assets/22087913/60d52a0e-f4d8-4ada-bf32-6d9a40323c6b)


5. Refactorización de openDetailPerformer:

    - Uso de apply para simplificar la creación y configuración del Intent.

![image](https://github.com/pbuitragom/MISW-4203-Mobile/assets/22087913/01c8359a-b7d0-4463-947f-efab3ef933c8)

- uso de memoria antes de la optimización en la activity

![image](https://github.com/pbuitragom/MISW-4203-Mobile/assets/22087913/50adf173-9cac-43ea-ba31-29eee76f0141)


- uso de memoria después de la optimización en la activity

![image](https://github.com/pbuitragom/MISW-4203-Mobile/assets/22087913/4873011c-268d-4f8e-aa4f-37d57691fa9b)


