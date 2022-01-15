Welcome to the servicio-notas wiki!

## Nivel de acabado

Nuestro microservicio cumple con los requisitos básicos más 3 características de microservicio avanzado obtener la nota de 7.

## Justificación  de  cómo han  ido  consiguiendo  cada  uno  de  los requisitos del microservicio.

Primeramente se hizo todo lo de un microservicio básico para obtener 5 puntos con conexión a un cluster alojado en la nube proporcionado mongo atlas y despliegue automático en okteto. Esto se alcanzó siguiendo la serie de vídeos publicados por el profesor, pero utilizando clases en el frontend en lugar de hooks, según tutoriales de youtube, ya que nos pareció más ordenado. Cuando nos encontramos con algún problema primero investigamos en fuentes como stackoverflow o youtube. Hubo momentos donde fallaba a pesar de tener todo bien configurado así que pedimos ayuda al profesor.

Después por cuestión de tiempo se decidió solo hacer 3 características avanzadas que se encuentran funcionando.

1. Frontend con enrutamiento para todo el frontend común, esto se hizo en etapas tempranas del proyecto para que cada pareja pudiera ir trabajando en su carpeta y su rama.
2. Documentar la api con swagger.

Después se decidió agregar una funcionalidad extra porque no estábamos seguros si el enrutamiento en el frontend común sería tomado en cuenta, así que decidimos hacer:

3. Carga de archivos en la nube de amazon S3.

## Análisis de los esfuerzos (en horas) dedicadas por cada uno.

1 día = 12 horas.

* Más o menos 1 día por cada lección, en realidad hubo lecciones que nos tomaron menos de 1 día, como la primera de instalar el entorno o la de autenticación, pero otras, las que tienen muchos videos, nos tomaron más de 1 día, así que lo redondeamos a 1 día por lección, total 8 días.
* Más o menos 1 día por cada característica avanzada: 3 días.
* Más o menos 2 días investigando y resolviendo problemas: 2 días.

8 + 3 + 2 = 13 días.
13 * 12 = 156 horas.

## Conclusiones / Lecciones aprendidas.

1. Cuando publicamos la parte de S3 inicialmente colocamos el key y el secret de amazon en el repositorio, en pocas horas amazon envió un email indicando que un secret key de la cuenta estaba expuesto en un repositorio público de github, así que lo pusieron en cuarentena, que quiere decir que le agregaron una política que inutilizaba ese key para acceder a S3, entonces intentamos pasar las variables como se pasó la de mongo atlas, se creó un secret en okteto, pero ahí nos conseguimos con el problema de cómo hacerle llegar ese secret al código.

2. Después de algunas búsquedas nos dimos cuenta que la documentación en okteto parece estar incompleta porque realmente muchas de esas configuraciones son kubernetes y helm, así que empezamos a investigar en la documentación de kubernetes y helm y vimos que hay que crear la variable en el archivo values con un valor cualquier, pero esta puede ser sobreescrita con helm, entonces entendimos que el flujo del secret de octeto es:

> 1. se crea el octeto secret
> 2. se le pasa en octeto-pipeline mediante el uso de la opción –set
> 3. se debe crear en el values.yaml
> 4. se debe hacer referencia a values en api-deployment.yaml


