## Funcionalidades

[ABCall Web](https://abcall-web-460072ffa983.herokuapp.com/es-CO/auth)

Con respecto al aplicativo móvil, el APK se encuentra en la [raíz del proyecto](https://github.com/johabeltran88/abcall-mobile) y se podrá descargar en cualquier Androind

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

[Jira Backlog sprint 3](https://miso-proyecto-final.atlassian.net/jira/software/projects/SCRUM/boards/1/backlog)

![image](https://github.com/user-attachments/assets/202668a2-adcf-48af-89a6-d86d8a94e52b)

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

### Ejecución de pruebas

Se realizaron 3 tipos de pruebas manuales, unitarias y automáticas e2e, no hubo bugs durante la ejecución de estas pruebas.

#### Pruebas manuales

[Pruebas manuales backend](https://docs.google.com/spreadsheets/d/1IN_qmNW0xpMVKH6zWEder_V3gqESjST6/edit?usp=sharing&ouid=114130762491202943320&rtpof=true&sd=true)

[Pruebas manuales frontend](https://docs.google.com/spreadsheets/d/1l1fY3IhEGQBeeJ02jJndCd4KrWDxXuYOTXWW1Jokhwc/edit?usp=sharing)

[Pruebas manuales móvil](https://docs.google.com/spreadsheets/d/1TZhP5BZlhD0VpJlOnmxQr28I3TLzEZFu/edit?usp=sharing&ouid=112916337251866759882&rtpof=true&sd=true)

#### Pruebas unitarias

##### Backend

![Imagen pruebas unitarias 2](https://github.com/user-attachments/assets/87e36e50-d721-4e28-be90-54cd11d3ded0)

##### Frontend

![image](https://github.com/user-attachments/assets/293a176a-94f1-42a4-9903-20e572c41c4f)

##### Móvil

![image](https://github.com/user-attachments/assets/0996bb47-e75a-4e72-becb-a8583644bdf3)

#### Pruebas e2e

[Postman backend](https://docs.google.com/spreadsheets/d/1IIF5SipbQV5DWo0hMwSv39oFPRC5yq5j/edit?usp=sharing&ouid=112916337251866759882&rtpof=true&sd=true)

[Pruebas e2e Frontend](https://drive.google.com/file/d/1B6j6zhwbvR5wGoDvGflmUETfv252C0Vq/view)

[Pruebas e2e móvil](https://drive.google.com/file/d/1nKcgRn0BgKSS7XQt7_Jjy2tSLl0T_Zzp/view?usp=sharing)

### Revisión automática de código

Evidencia de los actions y la ejecución de pruebas automática

![image](https://github.com/user-attachments/assets/b618534f-856e-4248-bdb4-8f27f347406c)

![image](https://github.com/user-attachments/assets/4ba67615-3d5e-4454-906b-b02ca636eb42)

![image](https://github.com/user-attachments/assets/7495c378-0268-41b0-99a4-8e255844d02a)

### Evidencias de avance semanal

[Burndown chart](https://miso-proyecto-final.atlassian.net/jira/software/projects/SCRUM/boards/1/reports/burndown?source=overview)

[Velocity chart](https://docs.google.com/spreadsheets/d/1IiTjcgTwaYj1Md6pSz42WnfAlBD3ham1vU7y1bXKaHE/edit?usp=sharing)

[Value chart](https://docs.google.com/spreadsheets/d/1UuiHBFw5ju3kwptyu51Q0NG9MYsBqhBlKePGkXl9JkA/edit?usp=sharing)