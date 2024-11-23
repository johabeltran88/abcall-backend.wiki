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

Se realizaron 4 tipos de pruebas: manuales, unitarias, automáticas e2e y de carga, no hubo bugs durante la ejecución de estas pruebas.

#### Pruebas manuales

[Pruebas manuales backend](https://docs.google.com/spreadsheets/d/1IN_qmNW0xpMVKH6zWEder_V3gqESjST6/edit?usp=sharing&ouid=114130762491202943320&rtpof=true&sd=true)

[Pruebas manuales frontend](https://docs.google.com/spreadsheets/d/1l1fY3IhEGQBeeJ02jJndCd4KrWDxXuYOTXWW1Jokhwc/edit?usp=sharing)

[Pruebas manuales móvil](https://docs.google.com/spreadsheets/d/1TZhP5BZlhD0VpJlOnmxQr28I3TLzEZFu/edit?usp=sharing&ouid=112916337251866759882&rtpof=true&sd=true)

#### Pruebas unitarias

##### Backend

![Pruebas unitarias 2](https://github.com/user-attachments/assets/f6f8b60f-8acd-49f5-b81f-13f3dd064a9e)

##### Frontend

![image](https://github.com/user-attachments/assets/1d899097-2dfe-4c83-9fd2-e772d82d7533)

##### Móvil

![image](https://github.com/user-attachments/assets/fb83c05a-d922-4bc0-8e5e-f93bc26510b9)

#### Pruebas e2e

[Postman backend](https://docs.google.com/spreadsheets/d/1IIF5SipbQV5DWo0hMwSv39oFPRC5yq5j/edit?usp=sharing&ouid=112916337251866759882&rtpof=true&sd=true)

[Pruebas e2e Frontend](https://drive.google.com/file/d/1Bpgiw6zz62Ry5Tn-XB3y6J43Oz0RZ0Ti/view?usp=sharing)

[Pruebas e2e móvil](https://drive.google.com/file/d/1iUFCefeet4Ev8eyJxiyU-PHRgRnmG-9e/view?usp=sharing)

#### Pruebas de carga

Se realizaron pruebas de carga donde se usaron 50, 100, 200 y 500 usuarios virtuales concurrentes durante 3 minutos donde siempre tuvimos respuestas exitosas, evidenciando que el sistema soporta una carga de hasta 500 usuarios virtuales concurrentes sin generar degradación de ninguna de sus instancias:

[Prueba 50 vu por 3 minutos](https://type-bad-code.com/load-test/50vu_3m.html)

[Prueba 100 vu por 3 minutos](https://type-bad-code.com/load-test/100vu_3m.html)

[Prueba 200 vu por 3 minutos](https://type-bad-code.com/load-test/200vu_3m.html)

[Prueba 500 vu por 3 minutos](https://type-bad-code.com/load-test/500vu_3m.html)

### Revisión automática de código

Evidencia de los actions y la ejecución de pruebas automática

![image](https://github.com/user-attachments/assets/51d14c94-34da-4a01-9b2a-29fd62d88a02)

![image](https://github.com/user-attachments/assets/58ea30b0-d66f-4b4a-b1d3-71c7c6807907)

![image](https://github.com/user-attachments/assets/78b143e1-6be3-416b-b200-20f09e463931)

## Evidencias de cierre de sprint

[Burndown chart](https://miso-proyecto-final.atlassian.net/jira/software/projects/SCRUM/boards/1/reports/burndown?source=overview)

[Velocity chart](https://docs.google.com/spreadsheets/d/1IiTjcgTwaYj1Md6pSz42WnfAlBD3ham1vU7y1bXKaHE/edit?usp=sharing)

[Value chart](https://docs.google.com/spreadsheets/d/1UuiHBFw5ju3kwptyu51Q0NG9MYsBqhBlKePGkXl9JkA/edit?usp=sharing)

[Releaseburdown chart](https://docs.google.com/spreadsheets/d/1cTSRwqyL8p1t-Hz89p_uP-oLZ7SEd2fYTKiRSj4Jnnk/edit?usp=sharing)

[Codecoverage chart backend](https://type-bad-code.com/coverage-backend/)

[Codecoverage chart frontend](https://type-bad-code.com/coverage-web/)

[Codecoverage chart móvil](https://type-bad-code.com/coverage-mobile/)

[Retrospectiva Miro](https://miro.com/app/board/uXjVLAq6V60=/?share_link_id=472500782053)

## Documentación del producto final

[Documentación técnica del producto.pdf](https://github.com/user-attachments/files/17881832/Documentacion.tecnica.proyecto.pdf)

[Manual de usuario aplicación móvil ABCall.pdf](https://github.com/user-attachments/files/17881833/Manual.de.usuario.aplicacion.movil.ABCall.pdf)

[Manual de Usuario WEB ABCall.pdf](https://github.com/user-attachments/files/17881834/Manual.de.Usuario.WEB.ABCall.pdf)
