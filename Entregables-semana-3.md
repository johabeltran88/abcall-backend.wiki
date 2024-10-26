## Configuración del ambiente de trabajo Devops

### Parametrización de integración continua / despliegue continuo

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

### Sprint Backlog y asignación por integrante

[Jira Backlog sprint 2](https://miso-proyecto-final.atlassian.net/jira/software/projects/SCRUM/boards/1/backlog)

![image](https://github.com/user-attachments/assets/a46b7b99-9ff7-414b-b8c2-5bd3873a2150)

### Commits / pullrequest

### Commits / pullrequest

En todos los repositorios se usó un pipeline para subir el desarrollo desde las ramas de trabajo a la rama develop y main de acuerdo al caso. De la rama develop a master era obligatoria la revisión y aprobación del PR por parte de los compañeros como se observa a continuación en los siguientes links:

[PRs backend](https://github.com/johabeltran88/abcall-backend/pulls?q=is%3Apr+is%3Aclosed)

[Commits backend](https://github.com/johabeltran88/abcall-backend/commits/main/)

[PRs frontend](https://github.com/Esteban1099/abcall-web/pulls?q=is%3Apr+is%3Aclosed)

[Commits frontend](https://github.com/Esteban1099/abcall-web/commits/main/)

[PRs móvil](https://github.com/johabeltran88/abcall-mobile/pulls?q=is%3Apr+is%3Aclosed)

[Commits móvil](https://github.com/johabeltran88/abcall-mobile/commits/main/)
