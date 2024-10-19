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

[Pruebas manuales móvil](https://docs.google.com/spreadsheets/d/1BqucDhbe1VgcJ9HOAlSNkBAQ2zcPzd6t/edit?usp=sharing&ouid=112916337251866759882&rtpof=true&sd=true)

#### Pruebas unitarias

##### Backend

![image](https://github.com/user-attachments/assets/0bba1e7b-10cb-4ee7-becc-ff8d77f9bb77)

##### Frontend

![image](https://github.com/user-attachments/assets/d38bc921-6ae2-43f1-9621-f05239c2f081)

##### Móvil

![image](https://github.com/user-attachments/assets/af839199-1142-4476-93f5-ea7467622ebf)

#### Pruebas e2e

[Postman backend](https://docs.google.com/spreadsheets/d/1IIF5SipbQV5DWo0hMwSv39oFPRC5yq5j/edit?usp=sharing&ouid=112916337251866759882&rtpof=true&sd=true)

[Pruebas e2e Frontend](https://drive.google.com/file/d/1aCucOz1kppDGnP9YdQ3OHatMSzRbWQd8/view?usp=sharing)

[Pruebas e2e móvil](https://drive.google.com/file/d/1xEYvWU_zZ9WmD7oak7pILkYjfFpB9V5J/view?usp=sharing)

### Peer review

Como se mencionó anteriormente la revisión y aprobación de los PR era obligatoria para pasar a main en todos los repositorios, anexo evidencias de los PRs

[PRs backend](https://github.com/johabeltran88/abcall-backend/pulls?q=is%3Apr+is%3Aclosed)

[PRs frontend](https://github.com/Esteban1099/abcall-web/pulls?q=is%3Apr+is%3Aclosed)

[PRs móvil](https://github.com/johabeltran88/abcall-mobile/pulls?q=is%3Apr+is%3Aclosed)

### Revisión automática de código

Evidencia de los actions y la ejecución de pruebas automática

![image](https://github.com/user-attachments/assets/91dab039-9339-4bbd-945e-b89b63a7d1d8)

![image](https://github.com/user-attachments/assets/cdf2ea43-3ca0-475d-a433-e32283d74fc1)

![image](https://github.com/user-attachments/assets/dcd0b3a8-7d0e-420a-b3d6-772ae6aaf197)

## Evidencias de cierre de sprint

[Burndown chart](https://miso-proyecto-final.atlassian.net/jira/software/projects/SCRUM/boards/1/reports/burndown?source=overview)

[Velocity chart](https://docs.google.com/spreadsheets/d/1IiTjcgTwaYj1Md6pSz42WnfAlBD3ham1vU7y1bXKaHE/edit?usp=sharing)

[Value chart](https://docs.google.com/spreadsheets/d/1UuiHBFw5ju3kwptyu51Q0NG9MYsBqhBlKePGkXl9JkA/edit?usp=sharing)

[Releaseburdown chart](https://docs.google.com/spreadsheets/d/1cTSRwqyL8p1t-Hz89p_uP-oLZ7SEd2fYTKiRSj4Jnnk/edit?usp=sharing)

[Codecoverage chart backend](https://type-bad-code.com/coverage-backend/)

[Codecoverage chart frontend](https://type-bad-code.com/coverage-web/)

[Codecoverage chart móvil](https://type-bad-code.com/coverage-mobile/)

[Retrospectiva Miro](https://miro.com/welcomeonboard/VElYMXN1SVBPQUZPcU1YR3MzeUphN1NNOVJPUHg1QzY3MFI2RGk3SmlPbkZrck11azN0dVdMdFV2NWFueFZSRHwzNDU4NzY0NTU1MzY0OTEwMzM2fDI=?share_link_id=987953265994)