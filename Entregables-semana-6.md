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

### Ejecución de pruebas

Se realizaron 3 tipos de pruebas manuales, unitarias y automáticas e2e, no hubo bugs durante la ejecución de estas pruebas.

#### Pruebas manuales

[Pruebas manuales backend](https://docs.google.com/spreadsheets/d/1IN_qmNW0xpMVKH6zWEder_V3gqESjST6/edit?usp=sharing&ouid=114130762491202943320&rtpof=true&sd=true)

[Pruebas manuales frontend](https://docs.google.com/spreadsheets/d/1l1fY3IhEGQBeeJ02jJndCd4KrWDxXuYOTXWW1Jokhwc/edit?usp=sharing)

[Pruebas manuales móvil](https://docs.google.com/spreadsheets/d/1TZhP5BZlhD0VpJlOnmxQr28I3TLzEZFu/edit?usp=sharing&ouid=112916337251866759882&rtpof=true&sd=true)

#### Pruebas unitarias

##### Backend

![Pruebas unitarias 2](https://github.com/user-attachments/assets/f6f8b60f-8acd-49f5-b81f-13f3dd064a9e)

##### Frontend

![image](https://github.com/user-attachments/assets/524c0833-fbde-4cee-86a8-27086eccdcac)

##### Móvil

![image](https://github.com/user-attachments/assets/0996bb47-e75a-4e72-becb-a8583644bdf3)

#### Pruebas e2e

[Postman backend](https://docs.google.com/spreadsheets/d/1IIF5SipbQV5DWo0hMwSv39oFPRC5yq5j/edit?usp=sharing&ouid=112916337251866759882&rtpof=true&sd=true)

[Pruebas e2e Frontend](https://drive.google.com/file/d/1Bpgiw6zz62Ry5Tn-XB3y6J43Oz0RZ0Ti/view?usp=sharing)

[Pruebas e2e móvil](https://drive.google.com/file/d/1nKcgRn0BgKSS7XQt7_Jjy2tSLl0T_Zzp/view?usp=sharing)

### Revisión automática de código

Evidencia de los actions y la ejecución de pruebas automática

![image](https://github.com/user-attachments/assets/cd833b3e-455a-413f-841a-3286aa62ca0a)

![image](https://github.com/user-attachments/assets/205bb3cb-b8ac-40dd-a7d4-8cc76d3f3c8d)

![image](https://github.com/user-attachments/assets/5f34a6ab-098b-4e27-8e82-dd8c732499ed)

## Evidencias de cierre de sprint

[Burndown chart](https://miso-proyecto-final.atlassian.net/jira/software/projects/SCRUM/boards/1/reports/burndown?source=overview)

[Velocity chart](https://docs.google.com/spreadsheets/d/1IiTjcgTwaYj1Md6pSz42WnfAlBD3ham1vU7y1bXKaHE/edit?usp=sharing)

[Value chart](https://docs.google.com/spreadsheets/d/1UuiHBFw5ju3kwptyu51Q0NG9MYsBqhBlKePGkXl9JkA/edit?usp=sharing)
