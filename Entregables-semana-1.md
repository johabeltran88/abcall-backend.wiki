### Parametrización de integración continua y despliegue continúo

#### Repositorio backend

##### Github actions

* [Integración de feature branch a develop](https://github.com/johabeltran88/abcall-backend/blob/main/.github/workflows/integration_to_Develop.yaml) Este pipeline se asegura que al realizar un push sobre una rama que contenga el nombre "feature" y que además el commit tenga la palabra deploy se realice un merge desde develop y así mismo ejecuta los test unitarios, si los test unitarios son correctos y cumplen con la cobertura de código configurada, se realiza el merge desde feature hacía develop.
* [Generación de rama release](https://github.com/johabeltran88/abcall-backend/blob/main/.github/workflows/integration_to_Release.yaml) Este pipeline se asegura que al realizar un push sobre la rama develop y si el commit tiene la palabra "release" se ejecuten las pruebas unitarias en develop; si los test unitarios son correctos y cumplen con la cobertura de código configurada, se crea la rama de release.

##### AWS

* [AWS code build](https://us-east-1.console.aws.amazon.com/codesuite/codebuild/503561418997/projects/code-build-abcall-backend/history?region=us-east-1&builds-meta=eyJmIjp7InRleHQiOiIiLCJzdGF0dXMiOiIifSwicyI6e30sIm4iOjIwLCJpIjowfQ) Este servicio se encarga de generar la imagen y verificar las pruebas unitarias con cobertura de código, y si esto es exitoso, realiza el deploy de la imagen a través de un pipeline de AWS.
* [AWS code pipeline](https://us-east-1.console.aws.amazon.com/codesuite/codepipeline/pipelines/abcall-backend-pipeline/view?region=us-east-1) Este es el encargado de ejecutar el build mencionado anteriormente y realizar el despliegue en Amazon ECS con una estrategia  Blue/Green.

#### Repositorio Frontend Web

##### Github actions

* [Integración de feature branch a develop](https://github.com/Esteban1099/abcall-web/blob/main/.github/workflows/integration_to_Develop.yaml) Este pipeline se asegura que al realizar un push sobre una rama que contenga el nombre "feature" y que además el commit tenga la palabra deploy se realice un merge desde develop y así mismo ejecuta los test unitarios, si los test unitarios son correctos y cumplen con la cobertura de código configurada, se realiza el merge desde feature hacía develop.
* [Generación de rama release](https://github.com/Esteban1099/abcall-web/blob/main/.github/workflows/integration_to_Release.yaml) Este pipeline se asegura que al realizar un push sobre la rama develop y si el commit tiene la palabra "release" se ejecuten las pruebas unitarias en develop; si los test unitarios son correctos y cumplen con la cobertura de código configurada, se crea la rama de release.

##### Heroku (se debe autenticarse para poder acceder al link a continuación)

* [Integración continúa en Heroku](https://dashboard.heroku.com/apps/abcall-web/deploy/github) Se creó una aplicación para desplegar bajo node js el frontend de abcall, en donde se configuró el despliegue continúo mediante el repositorio de github desde la rama main del proyecto. Con esto, cada vez que se haga un release a la rama main se va desplegar en Heroku la versión actualizada de la aplicación.

#### Repositorio Frontend Móvil

##### Github actions

* [Integración de feature branch a develop](https://github.com/johabeltran88/abcall-mobile/blob/develop/.github/workflows/integration_to_Develop.yaml) Este pipeline se asegura que al realizar un push sobre una rama que contenga el nombre "feature" y que además el commit tenga la palabra deploy se realice un merge desde develop y así mismo ejecuta los test unitarios, si los test unitarios son correctos y cumplen con la cobertura de código configurada, se realiza el merge desde feature hacía develop.
* [Generación de rama release](https://github.com/johabeltran88/abcall-mobile/blob/develop/.github/workflows/integration_to_Develop.yaml) Este pipeline se asegura que al realizar un push sobre la rama develop y si el commit tiene la palabra "release" se ejecuten las pruebas unitarias en develop; si los test unitarios son correctos y cumplen con la cobertura de código configurada, se crea la rama de release.

### Sprint backlog y asignación por integrante

[Jira sprint 1](https://miso-proyecto-final.atlassian.net/jira/software/projects/SCRUM/boards/1/backlog)

### Commits y PR

[Repositorio backend](https://github.com/johabeltran88/abcall-backend)

[Repositorio Frontend wed](https://github.com/Esteban1099/abcall-web)

[Repositorio móvil](https://github.com/johabeltran88/abcall-mobile/tree/develop)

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

### Ejecución de pruebas

Hasta el momento solo se han realizado pruebas de la ejecución de los github actions y con estas algunas pruebas unitarias para su verificación.

[Evidencias github actions backend](https://github.com/Esteban1099/abcall-web/actions)

[Evidencias github actions frontend](https://github.com/Esteban1099/abcall-web/actions)

[Evidencias github actions móvil](https://github.com/johabeltran88/abcall-mobile/actions)

### Burndown chart

[Sprint brundown chart](https://miso-proyecto-final.atlassian.net/jira/software/projects/SCRUM/boards/1/reports/burndown?source=overview)

### Velocity chart

[Velocity chart](https://docs.google.com/spreadsheets/d/1IiTjcgTwaYj1Md6pSz42WnfAlBD3ham1vU7y1bXKaHE/edit?gid=0#gid=0)

### Value chart

[Value chart](https://docs.google.com/spreadsheets/d/1UuiHBFw5ju3kwptyu51Q0NG9MYsBqhBlKePGkXl9JkA/edit?usp=sharing)

