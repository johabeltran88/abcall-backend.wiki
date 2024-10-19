## Evidencias de avance devops

### Commits / pullrequest

En todos los repositorios se usó un pipeline para subir el desarrollo desde las ramas de trabajo a la rama develop y main de acuerdo al caso. De la rama develop a master era obligatoria la revisión y aprobación del PR por parte de los compañeros como se observa a continuación en los siguientes links:

[PRs backend](https://github.com/johabeltran88/abcall-backend/pulls?q=is%3Apr+is%3Aclosed)

[Commits backend](https://github.com/johabeltran88/abcall-backend/commits/main/)

[PRs frontend](https://github.com/Esteban1099/abcall-web/pulls?q=is%3Apr+is%3Aclosed)

[Commits frontend](https://github.com/Esteban1099/abcall-web/commits/main/)

[PRs móvil](https://github.com/johabeltran88/abcall-mobile/pulls?q=is%3Apr+is%3Aclosed)

[Commits móvil](https://github.com/johabeltran88/abcall-mobile/commits/main/)

### Flujo de trabajo y estrategia de versionamiento

#### Ramas
| Nombre rama |Propósito |
|------------------------|--------------|
|main|Contiene cada una de las versiones del producto. La última versión de esta rama es la que está desplegada en producción|
|develop|Rama en la que se integran las nuevas funcionalidades del producto. Contiene la historia detallada de la evolución del producto|
|feature - *|Rama temporal para el desarrollo de cada historia de usuario; el "*" será reemplazado por el nombre de la tarea en Jira|

#### Acuerdos

| Acción| Quién | Cuándo | Dónde |
|------------------------|--------------|-----------------|-----------------|
| Los mensajes de los commits deben tener el identificador de la historia de usuario asociada al desarrollo – texto indicando que se ajusto| Cualquier integrante del grupo | Commit | Repositorio local y remoto de acuerdo a la funcionalidad|
|Antes de iniciar el desarrollo de una nueva historia de usuario se debe crear una nueva rama desde develop y hacer pull del reporsitorio remoto de la misma |Cualquier integrante del grupo | Pull | Repositorio local |
|Avisar al compañero cuando se realiza un merge al repositorio remoto develop mediante slack |Cualquier integrante del grupo | merge| Repositorio remoto|
|Al generar un conflicto en el merge, se debe notificar al compañero y reunirnos para solucionar el conflicto  | Cualquier integrante del grupo | merge-Conflicts| Repositorio remoto|
|El repositorio de trabajo va a manejar Git Action, por lo tanto se estableció que para realizar merge entre las ramas feature y develop se deberá usar el comentario en el commit debe contener "deploy" y para realizar el commit desde develop a main el comentario debe contener la palabra "Release". | Cualquier integrante del grupo | commit - push |Repositorio remoto|