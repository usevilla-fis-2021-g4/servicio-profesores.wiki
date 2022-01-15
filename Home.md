Welcome to the servicio-profesores wiki!

## El nivel de acabado al que se presentan.

Nuestro microservicio cumple con los requisitos básicos más 3 características de microservicio avanzado para un nivel de acabado de 7 puntos.

Adicionalmente hay 1 característica de aplicación avanzada que es enrutamiento en el frontend integrado para todos los microservicios que también puede aportar cierto valor a la hora de hacer el cómputo de los puntos.

## Justificación  de  cómo han  ido  consiguiendo  cada  uno  de  los requisitos del microservicio.

Primeramente se hizo todo lo de un microservicio básico para obtener 5 puntos con conexión a mongo atlas y despliegue automático en okteto. Esto se alcanzó siguiendo la serie de videos publicados por el profesor, pero utilizando clases en el frontend en lugar de hooks, según tutoriales de youtube, ya que nos pareció más ordenado. Cuando nos encontramos con algún problema primero investigamos en fuentes como stackoverflow o youtube. Hubo momentos donde fallaba a pesar de tener todo bien configurado así que pedimos ayuda al profesor.

Después por cuestión de tiempo se decidió solo hacer 3 características avanzadas para llegar a 7 puntos.

1. Frontend con enrutamiento para todo el frontend común, esto se hizo en etapas tempranas del proyecto para que cada pareja pudiera ir trabajando en su carpeta y su rama.
2. Consumir una api externa que genera contraseñas para el formulario de creación del profesor.
3. Documentar la api con swagger.

Después se decidió agregar una funcionalidad extra porque no estábamos seguros si el enrutamiento en el frontend común sería tomado en cuenta, así que decidimos hacer:

4. Carga de archivos en la nube de amazon S3.

Después de eso nos dimos cuenta que el servicio de profesores es consumido por los otros microservicios pero el mismo no consume a nadie, así que, para satisfacer el requisito de consumir otros microservicios, decidimos crear el repositorio https://github.com/usevilla-fis-2021-g4/servicio-profesores-cliente que a su vez también sirve de ejemplo para las otras parejas de como consumir nuestro servicio.

## Análisis de los esfuerzos (en horas) dedicadas por cada uno.

1 día = 12 horas.

* Más o menos 1 día por cada lección, en realidad hubo lecciones que nos tomaron menos de 1 día, como la primera de instalar el entorno o la de autenticación, pero otras, las que tienen muchos videos, nos tomaron más de 1 día, así que lo redondeamos a 1 día por lección, total 8 días.
* Más o menos 1 día por cada característica avanzada: 3 días.
* Más o menos 2 días investigando y resolviendo problemas: 2 días.

8 + 3 + 2 = 13 días.
13 * 12 = 156 horas.

## Conclusiones / Lecciones aprendidas.

1. Quisimos reutilizar el get que lista todos los profesores para que sirviera también para obtener un profesor por identificación, todo funcionaba bien, pero cuando estábamos haciendo la documentación con swagger nos mostró error ya que el get no debe recibir un requestBody, entonces tuvimos que hacer un método aparte solo para obtener profesor por identificación.

2. Cuando publicamos la parte de S3 inicialmente colocamos el key y el secret de amazon en el repositorio, en pocas horas amazon envió un email indicando que un secret key de la cuenta estaba expuesto en un repositorio público de github, así que lo pusieron en cuarentena, que quiere decir que le agregaron una política que inutilizaba ese key para acceder a S3, entonces intentamos pasar las variables como se pasó la de mongo atlas, se creó un secret en octeto, pero ahí nos conseguimos con el problema de cómo hacerle llegar ese secret al código.

3. Después de algunas búsquedas nos dimos cuenta que la documentación en okteto parece estar incompleta porque realmente muchas de esas configuraciones son kubernetes y helm, así que empezamos a investigar en la documentación de kubernetes y helm y vimos que hay que crear la variable en el archivo values con un valor cualquier, pero esta puede ser sobreescrita con helm, entonces entendimos que el flujo del secret de octeto es:

> 1. se crea el octeto secret
> 2. se le pasa en octeto-pipeline mediante el uso de la opción –set
> 3. se debe crear en el values.yaml
> 4. se debe hacer referencia a values en api-deployment.yaml

Más que aprender, recordamos que nunca se deben colocar datos sensibles en el repositorio.


