### Forum-service
## Descripción
El microservicio de Foro se encarga de gestionar los foros de cada curso en el que los usuarios pueden participar dejando sus mensajes o comentarios sobre los mismos. Tiene como objetivo principal ejecutar el papel de canal de comunicación entre los usuarios para resolver dudas o hacer comentarios de cualquier tipo sobre el curso. 

El **Forum-service** incluye las siguientes funcionalidades:

1. **Creación de foro**: Cuando un curso es creado, se crea automáticamente el foro asociado.
2. **Actualización del foro**: Solo el usuario que creó el curso puede actualizar el título del mismo.
3. **Eliminación del foro**: En el momento en el que un curso es eliminado el foro asociado al mismo también lo es.
4. **Consulta del foro asociado al curso**: A través del curso se podrá acceder al foro del mismo.
     

Dentro de cada foro los usuarios podrán ver los mensajes que otros usuarios hayan añadido y añadir nuevos para ello se ha creado otro micro servicio llamado **ForumMessage-service** que incluye las siguientes funcionalidades:



1. **Creación de mensaje de foro**: Los usuarios podrán añadir mensajes al foro mediante un campo de texto.
2. **Actualización del mensaje del foro**: Los usuarios podrán editar el texto del mensaje que previamente han añadido al foro.
3. **Eliminación del mensaje del foro**: Los usuarios podrán eliminar los mensajes que previamente hayan incluido en el foro.
4. **Consulta de mensajes**: Los usuarios accediendo al foro podrán ver todos los mensajes que este contiene.


Ambos micro servicios se conectan con otros módulos de la aplicación mediante un sistema de comunicación síncrona y está diseñada para integrarse en la arquitectura general de TeachMe.


# Nivel de acabado y evidencias

El nivel de acabado del **Forum-service** está dirigido al nivel de hasta 9 puntos ya que se han desarrollados tantas funcionalidades básicas como las características avanzadas definidas en los requisitos del proyecto.

**Funcionalidades básicas:**
Se ha implementado un sistema CRUD completo, que permite gestionar los foros de manera eficiente:
● **GET**: Permite consultar el foro asociado a un curso.
● **POST**: Los usuarios con la creación de un curso se creará automáticamente el foro asociado.
● **UPDATE**: Permite a los usuarios editar el título del foro del curso creado.
● **DELETE**: Facilita la eliminación de foros cuando un curso se elimina.
Se ha implementado un sistema CRUD completo, que permite gestionar los mensajes de los foros de manera eficiente:
● **GET**: Permite consultar los mensajes del foro asociado a un curso.
● **POST**: Los usuarios podrán crear un mensajes en el foro.
● **UPDATE**: Permite a los usuarios editar el contenido del mensaje del foro.
● **DELETE**: Facilita la eliminación de mensajes de usuarios de un foro.


 
_La API debe tener un mecanismo de autenticación._
Se utiliza un token que se verifica a través de la api gateway. Con dicho token extraemos el userId gracia al método extractUserId(String token) ubicado en \src\main\java\com\mongodb\starter\student\UserService.java. Con este userId empleamos comprobaciones de seguridad verificando que el usuario que realiza las operaciones PUT, POST, DELETE es el propietario del forum y del forum message.

_Debe tener un frontend que permita hacer todas las operaciones de la API_
Este punto se puede comprobar con el vídeo de demostración.
 
_Debe estar desplegado y ser accesible desde la nube._
Nuestro servicio ha sido desplegado utilizando Microsoft Dev Box, servicio de Azure para entornos de desarrollo que garantiza un rendimiento óptimo, escalabilidad y seguridad.
 
_La API que gestione el recurso también debe ser accesible en una dirección bien versionada._
La dirección del recurso es "/api/v1/forums/{courseId}/" y para los mensajes que en el frontend aparecen en la misma ruta se ha implementado el siguiente endpoint "/api/v1/forums/{courseId}/messages".
Se debe tener una documentación de todas las operaciones de la API incluyendo las posibles peticiones y las respuestas recibidas.
Se ha utilizado Swagger para este punto. Como es uno de los requisitos avanzados se muestra su evidencia en dicho apartado.
 
_Debe tener persistencia utilizando MongoDB u otra base de datos no SQL._
Se ha utilizado MongoDB Atlas como base de datos, en mi caso he reutilizado un cluster que tenía creado de otra asignatura. 

Deben validarse los datos antes de almacenarlos en la base de datos
Para validarse los datos en el modelo se han implementado varios criterios de validación y usando jakarta se utiliza el método validator.validate() para validar que los datos rellenos cumplen con los requisitos.

_Se debe utilizar gestión del código fuente y mecanismos de integración continua_
Para la gestión del código se ha creado un repositorio en Github: [TeachMe-CloudUS/teachme-forummessage-service](https://github.com/TeachMe-CloudUS/teachme-forummessage-service). Así mismo, se utiliza una estructura de ramas basadas en GitFlow (main). Además, se utiliza Github Actions para la integración continua. Se puede ver definido en el .github/workflows un archivo ci.yml.

_Debe haber definida una imagen Docker del proyecto_
Se puede encontrar un archivo Dockerfile en la raíz del proyecto. Este es un archivo de texto con un conjunto de instrucciones que Docker utiliza para construir una imagen.

_Debe haber pruebas de componente para el código del backend y pruebas de integración con la base de datos_
Para las pruebas de componente se han creado clases de pruebas 
donde se definen diferentes métodos para testear el funcionamiento de las clases implementadas en diversos casos, tanto positivos como negativos.
forum\src\test\java\us\cloud\teachme\forum\ForumApplicationTests.java
forum\src\test\java\us\cloud\teachme\forum\ForumControllerIntegrationTest.java
forum\src\test\java\us\cloud\teachme\forum\ForumControllerUnitaryTest.java
forum\src\test\java\us\cloud\teachme\forum\ForumServiceIntegrationTest.java
forum\src\test\java\us\cloud\teachme\forum\ForumServiceUnitaryTest.java
forum\src\test\java\us\cloud\teachme\forumMessage\BadWordValidationServiceTest.java
forum\src\test\java\us\cloud\teachme\forumMessage\ForumMessageApplicationTests.java
forum\src\test\java\us\cloud\teachme\forumMessage\ForumMessageServiceIntegrationTest.java
forum\src\test\java\us\cloud\teachme\forumMessage\ForumMessageServiceIntegrationTest.java
forum\src\test\java\us\cloud\teachme\forumMessage\ForumMessageServiceUnitaryTest.java



# Características avanzadas:
● Implementar un frontend con rutas y navegación.
● Implementar pruebas en la interfaz de usuario.
● Consumir alguna API externa (distinta de las de los grupos de práctica) a través del backend o algún otro tipo de almacenamiento de datos en cloud como Amazon S3.
● Implementar el patrón “circuit breaker” en las comunicaciones con otros servicios.
● Implementar un mecanismo de autenticación basado en JWT o equivalente.
● Un mínimo de 20 pruebas de componente implementadas incluyendo escenarios positivos y negativos.
● Tener el API REST documentado con swagger (OpenAPI).

_Frontend con rutas y navegación_
En el proyecto de frontend \src\constant\routes.ts se encuentran declaradas todas las rutas. En concreto, se encuentra la ruta ‘forums/:id’ que te redirige al foro de un curso. A esta ruta se accede a través de un botón que está habilitado en el curso.

_Pruebas de interfaz de usuario_
Las pruebas de interfaz de usuario se han realizado mediante la herramienta Selenium. Se puede comprobar en \src\tests\Forum.test.ts.

_Consumir API externa_
La API externa implementada se usa para saber si el título del foro o el contenido de los mensajes del mismo contiene malas palabras. Cuando encuentra en alguna de esas cadena una mala palabra lo convierte en *. Si los contenidos contienen malas palabras no deja que se creen ni se editen.

_Implementar circuit breaker_
Se ha implementado Circuit breaker a través de la Api Gateway para gestionar las llamadas entre los microservicios.

_Pruebas de componentes_
En el apartado de funcionalidades básicas se ha descrito las distintas pruebas y los ficheros donde están implementadas las pruebas.
Swagger
Para completar este punto se ha utilizado la api de Swagger desde el backend. Puede encontrarse su configuración en: 
forum\src\main\java\us\cloud\teachme\forum\config\OpenApiConfig.java. Mediante el backend es accesible con la ruta http://localhost:8080/swagger-ui/index.html.
En el frontend se ha definido una página donde se incluye la documentación swagger de cada microservico. Definida en \src\pages\Swagger.tsx.