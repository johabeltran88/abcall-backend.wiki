### Parametrización de integración continua y despliegue continúo

#### Repositorio backend

##### Github actions

* [Integración de feature branch a develop](https://github.com/johabeltran88/abcall-backend/blob/main/.github/workflows/integration_to_Develop.yaml) Este pipeline se asegura que al realizar un push sobre una rama que contenga el nombre "feature" y que además el commit tenga la palabra deploy se realice un merge desde develop y así mismo ejecuta los test unitarios, si los test unitarios son correctos y cumplen con la cobertura de código configurada, se realiza el merge desde feature hacía develop.
* [Generación de rama release](https://github.com/johabeltran88/abcall-backend/blob/main/.github/workflows/integration_to_Release.yaml) Este pipeline se asegura que al realizar un push sobre la rama develop y si el commit tiene la palabra "release" se ejecuten las pruebas unitarias en develop; si los test unitarios son correctos y cumplen con la cobertura de código configurada, se crea la rama de release.

##### AWS

* [AWS code build](https://us-east-1.console.aws.amazon.com/codesuite/codebuild/503561418997/projects/code-build-abcall-backend/history?region=us-east-1&builds-meta=eyJmIjp7InRleHQiOiIiLCJzdGF0dXMiOiIifSwicyI6e30sIm4iOjIwLCJpIjowfQ) Este servicio se encarga de generar la imagen y verificar las pruebas unitarias con cobertura de código, y si esto es exitoso, realiza el deploy de la imagen a través de un pipeline de AWS.
* [AWS code pipeline](https://us-east-1.console.aws.amazon.com/codesuite/codepipeline/pipelines/abcall-backend-pipeline/view?region=us-east-1) Este es el encargado de ejecutar el build mencionado anteriormente y realizar el despliegue en Amazon ECS con una estrategia de Blue Green.



