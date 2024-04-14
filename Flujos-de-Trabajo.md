### Repositorios
| Nombre                        | Ubicación (URL)                                                                    | Propósito                                        |
|-------------------------------|-------------------------------------------------------------------------------------|--------------------------------------------------|
| vinilos-backend               | https://github.com/TheSoftwareDesignLab/BackVynils                                  | Backend para la aplicación móvil de Vinilos      |
| vinilos-android               | https://github.com/pbuitragom/MISW-4203-Mobile                                      | Aplicación Android para Vinilos                  |

### Flujo
El Flujo de trabajo sera Gitflow.
![image](https://github.com/pbuitragom/MISW-4203-Mobile/assets/142732610/5b2ad5ee-1b28-4a7c-bedb-73680cc6c8ee)

<img width="880" alt="image" src="https://github.com/pbuitragom/MISW-4203-Mobile/assets/142738381/2fc3be78-b1d4-4160-a024-28ced7814d35">




### Ramas
| Nombre rama             |Propósito   |
|-------------------------|------------|
| main                    | Rama principal del proyecto donde estará código fuente de la solución. |
|release   | Esta rama contiene el paquete de funcionalidades listas para ser entregadas al cliente, aquí­ se pueden realizar ajustes menores a la funcionalidad, pruebas o documentación de código.   |
| develop                 | Rama principal para integrar ramas temporales del proyecto donde estará código fuente de la solución. El Flujo de trabajo sera Gitflow. |
| ramas de feature        |  feature/numero-de-ticket-nombre-de-la-HU formato a ser utilizado para cada rama de las historias de usuario a ser implementadas. Por ejemplo: feature/08-consultar-album. El nombre de cada rama debe ser escrito sin usar mayúsculas. Estas ramas serán temporales hasta que sean incluidas en la rama main. |
|ramas de bug             |  proveniente del master bugfix/numero-de-ticket-del-bug formato a ser utilizado para cada rama que resuelvan un bug. Por ejemplo: bugfix/17-revision-bug-listar-albumes. El nombre de cada rama debe ser escrito sin usar mayúsculas. Estas ramas serán temporales hasta que sean incluidas en la rama main.                                                      |


### Acuerdos
Indicar los acuerdos del equipo para uso de los repositorios y ramas. Incluir acciones como creación y clonación de repositorios, actualizaciones e integraciones (mezclas).
| Acción                  | Quien      |Cuando      |Donde       |
|-------------------------|------------|------------|------------|
| Definición de trabajo | Cada desarrollador | En el tablero de trabajo se debe crear las tareas correspondientes que van a cubrir el desarrollo de cada historia de usuario en cada ciclo (Sprint) | Tablero de trabajo |
| Crear rama de feature  | Cada desarrollador | Cada desarrollador deberá crear una rama para la historia de usuario asignada.  | Máquina local |
| Actualizar rama de feature  | Cada desarrollador | Cada desarrollador deberá actualizar su rama local con la rama principal antes de comenzar su trabajo. | Máquina local  |
| Crear rama de bug - (Solo si aplica)  | Cada desarrollador | Cada desarrollador deberá crear una rama de bug en caso de tener que resolver algún bug. | Máquina local |
| Actualizar rama de bug - (Solo si aplica) | Cada desarrollador | Cada desarrollador deberá actualizar su rama local con la rama principal antes de comenzar su trabajo con el bug. | Máquina local  |
| Realizar Commits | Cada desarrollador | Se debe realizar un commit por cada caso de prueba en TDD y se debe generar otro commit con la lógica que dicha prueba pase satisfactoriamente. | Máquina local |
| Publicar cambios | Cada desarrollador | Cuando se crea un commit se debe subir al repositorio remoto | Máquina local |
| Mezclar cambios | Cada desarrollador | Cuando se finaliza un desarrollo se debe crear una “pull request” que deber ser aprobado por el compañero para poder integrar dichos cambios a develop.  El proceso de integración debe hacerse siguiendo la modalidad “squash and merge”. | Máquina local |
| Eliminar ramas | Cada desarrollador | Al finalizar el desarrollo de una historia de usuario y luego de ser aprobado e integrado en la rama principal, las ramas temporales remotas no deben ser eliminadas. | Máquina local |
| GitHub Actions mezclar cambios de ramas temporales a develop | Cada desarrollador | Al finalizar el desarrollo de una historia de usuario se debe generar un commit con la palabra FINALIZADO, para que el GitHub Actions se ejecute y mezcle los cambios automáticamente con la rama develop. | Máquina local |
| GitHub Actions Generar rama release y mezclar a master | Cada desarrollador | Cada vez que se quiera generar una rama release (se debe generar desde develop), se debe generar un commit vacío que contenga la palabra VERSIONADO. Asi el GitHub Actions se ejecute y mezcle los cambios automáticamente con la rama master| Máquina local |


