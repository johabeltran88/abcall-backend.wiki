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

![image](https://github.com/user-attachments/assets/bc46dd7a-e55d-4302-abca-34164bbbc71a)

##### Frontend

![image](https://github.com/user-attachments/assets/854c18e5-c95a-4256-abf6-0fc798f054cd)

##### Móvil

![image](https://github.com/user-attachments/assets/18b5935e-e3ff-40db-b9c6-e69f0d7bee9b)

#### Pruebas e2e

[Postman backend](https://docs.google.com/spreadsheets/d/1IIF5SipbQV5DWo0hMwSv39oFPRC5yq5j/edit?usp=sharing&ouid=112916337251866759882&rtpof=true&sd=true)

[Pruebas e2e Frontend](https://drive.google.com/drive/home?dmr=1&ec=wgc-drive-globalnav-goto)

[Pruebas e2e móvil](https://drive.google.com/file/d/1bGSkVaZW8N-lYbPhVIjO9GC91f1Me-v8/view?usp=sharing)

### Peer review

Como se mencionó anteriormente la revisión y aprobación de los PR era obligatoria para pasar a main en todos los repositorios, anexo evidencias de los PRs

[PRs backend](https://github.com/johabeltran88/abcall-backend/pulls?q=is%3Apr+is%3Aclosed)

[PRs frontend](https://github.com/Esteban1099/abcall-web/pulls?q=is%3Apr+is%3Aclosed)

[PRs móvil](https://github.com/johabeltran88/abcall-mobile/pulls?q=is%3Apr+is%3Aclosed)

### Revisión automática de código

Evidencia de los actions y la ejecución de pruebas automática

![image](https://github.com/user-attachments/assets/c6d907ca-e292-47e0-9eba-7f905bceb1e0)

![image](https://github.com/user-attachments/assets/70277aa2-8df2-4b53-aba7-6c442f6f454e)

![image](https://github.com/user-attachments/assets/3c6c798d-6a4e-4fec-9166-5c0ef974fed7)

## Evidencias de cierre de sprint

[Burndown chart](https://miso-proyecto-final.atlassian.net/jira/software/projects/SCRUM/boards/1/reports/burndown?source=overview)

[Velocity chart](https://docs.google.com/spreadsheets/d/1IiTjcgTwaYj1Md6pSz42WnfAlBD3ham1vU7y1bXKaHE/edit?usp=sharing)

[Value chart](https://docs.google.com/spreadsheets/d/1UuiHBFw5ju3kwptyu51Q0NG9MYsBqhBlKePGkXl9JkA/edit?usp=sharing)

[Releaseburdown chart](https://docs.google.com/spreadsheets/d/1cTSRwqyL8p1t-Hz89p_uP-oLZ7SEd2fYTKiRSj4Jnnk/edit?usp=sharing)

[Codecoverage chart backend](https://type-bad-code.com/coverage-backend/)

[Codecoverage chart frontend](https://type-bad-code.com/coverage-web/)

[Codecoverage chart móvil](https://type-bad-code.com/coverage-mobile/)

[Retrospectiva Miro](https://miro.com/welcomeonboard/cHdXMG5KdXRvcmRMTFowTDRhQ1o5Wk1EdHQ5WDhwa2JJd2FYNm0zYWJ3Rk81cFBkbEFXcDBSWEYzdGJXSHFnTnwzNDU4NzY0NTU1MzY0OTEwMzM2fDI=?share_link_id=653166967476)