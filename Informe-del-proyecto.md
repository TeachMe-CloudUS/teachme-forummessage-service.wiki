## 1 Introducción

### 1.1 Objetivo del documento
El objetivo de este documento es proporcionar una descripción integral de la aplicación desarrollada, detallando su funcionalidad, la arquitectura basada en microservicios, el nivel de acabado alcanzado y las evidencias que demuestran el cumplimiento de los requisitos establecidos.
Este documento está dirigido a desarrolladores, arquitectos de software, gestores de proyectos y demás interesados que necesiten comprender el diseño, desarrollo e implementación de la aplicación, así como evaluar su estado actual y su alineación con los objetivos definidos.
Además, busca servir como una guía técnica y de referencia que facilite la comprensión del sistema y la calificación del mismo.

### 1.2 Contexto
En un mundo cada vez más competitivo y en constante evolución, la educación y la capacitación profesional desempeñan un papel crucial para la inserción laboral y el desarrollo personal. La falta de acceso a plataformas accesibles y centralizadas que ofrezcan cursos relevantes y certificados reconocidos representa un desafío significativo para muchas personas que buscan mejorar sus habilidades y posicionarse mejor en el mercado laboral.
**TeachMe** surge como una solución innovadora para responder a esta necesidad, actuando como una plataforma de enseñanza en línea diseñada específicamente para personas interesadas en adquirir conocimientos y competencias mediante cursos. Su enfoque principal es brindar una experiencia educativa accesible y de calidad, con una oferta de cursos que incluye certificaciones profesionales que aumentan las oportunidades de inserción laboral.
La plataforma está dirigida tanto a usuarios que desean aprender como a aquellos que buscan mejorar su empleabilidad a través de certificaciones reconocidas. Al ofrecer un espacio centralizado y estructurado, TeachMe facilita la conexión entre los estudiantes y los recursos educativos, contribuyendo al desarrollo profesional de sus usuarios y a la reducción de brechas educativas.
Este contexto destaca la relevancia de TeachMe como una herramienta clave para enfrentar los retos actuales en el ámbito de la educación y la empleabilidad.

### 1.3 Resumen
TeachMe es una plataforma en línea diseñada para facilitar el acceso a la educación mediante cursos de alta calidad que promuevan el desarrollo profesional. La aplicación proporciona un entorno integral donde los usuarios pueden registrarse, explorar, seleccionar y completar cursos que se adapten a sus necesidades educativas, además de obtener certificaciones que respalden sus logros.
La aplicación está estructurada para ofrecer una experiencia de aprendizaje accesible, interactiva y efectiva a través de diversas funcionalidades clave:
1. **Registro y Login**: Los usuarios pueden crear una cuenta personal para acceder a la plataforma y administrar su progreso en los cursos. El sistema de login garantiza la seguridad y la personalización de la experiencia.
2. **Gestión de Perfil**: Los usuarios disponen de un perfil donde pueden visualizar su historial de cursos y certificados obtenidos. Este espacio también permite personalizar sus intereses y preferencias de aprendizaje.
3. **Selección de Cursos**: La plataforma presenta una amplia variedad de cursos organizados por categorías, con herramientas de búsqueda y filtrado que permiten a los usuarios encontrar el curso adecuado según sus intereses y objetivos.
4. **Foros de Discusión**: Cada curso incluye un foro donde los estudiantes pueden interactuar, plantear dudas y compartir ideas con otros usuarios y con los instructores. Esta funcionalidad fomenta el aprendizaje colaborativo y la resolución de problemas.1. 
5. **Sistema de Valoraciones**: Los usuarios pueden calificar los cursos que han realizado, proporcionando una retroalimentación valiosa para otros estudiantes. Este sistema ayuda a garantizar la calidad de los contenidos ofrecidos.
6. **Obtención de Certificados**: Al completar un curso, los estudiantes reciben un certificado digital que valida su aprendizaje y puede ser utilizado como respaldo para su inserción laboral o desarrollo profesional.
Con estas funcionalidades, TeachMe se posiciona como una solución educativa integral que no solo facilita el aprendizaje, sino que también crea un puente entre el conocimiento y el crecimiento profesional.

## 2. Descripción de la aplicación
### 2.1 Descripción general
TeachMe es una plataforma online que busca facilitar el acceso a la educación de una forma sencilla y práctica, ayudando a los usuarios a aprender nuevas habilidades y mejorar profesionalmente. Con un diseño pensado para ser fácil de usar, ofrece una variedad de herramientas que hacen que el proceso de aprendizaje sea más accesible y atractivo.

**Funcionalidades principales**

1. **Gestión de Usuarios**
Registro y Login: Los usuarios pueden crear una cuenta rápidamente usando su correo o redes sociales. Una vez registrados, pueden iniciar sesión y acceder a todo su contenido.
2. **Perfil Personalizado**
Perfil de Usuario: Cada usuario tiene su propio espacio donde puede ver los cursos que está haciendo, los que ha completado y los certificados que ha conseguido. 
3. **Catálogo de Cursos**
Cada curso tiene una descripción detallada, como los temas que se verán, los requisitos previos y quién lo enseña.
4. **Aprendizaje Colaborativo**
Foros y Comentarios: Cada curso tiene un foro donde los estudiantes pueden preguntar dudas, compartir ideas o hablar con los instructores. Es una buena manera de aprender con otros.
Notificaciones: El sistema envía avisos para que no te pierdas nada, como actualizaciones o mensajes relacionados con tus cursos.
5. **Certificación**
Cuando terminas un curso, recibes un certificado digital que puedes descargar y compartir, ideal para mejorar tu CV o perfil profesional.
6. **Opiniones y Recomendaciones**
Valoraciones de Cursos: Los usuarios pueden puntuar y dejar comentarios sobre los cursos que han hecho, ayudando a otros a decidir cuáles son los mejores.

**Usabilidad y Diseño**
TeachMe está diseñada para que cualquiera pueda usarla sin complicaciones. La interfaz es intuitiva, con menús claros y opciones fáciles de entender. Además, se adapta perfectamente a cualquier dispositivo, ya sea un ordenador, una tablet o un móvil.



**Público Objetivo**

TeachMe está pensada para:

* **Estudiantes**: Personas que quieren aprender algo nuevo para mejorar en sus estudios o en la vida en general.
* **Profesionales**: Gente que busca mejorar sus habilidades para encontrar un mejor trabajo o crecer en su carrera.
* **Empresas**: Equipos que necesitan formar a sus empleados de una forma práctica y efectiva.

### 2.2 Arquitectura
La app está construida con una arquitectura de microservicios. Este es un estilo de diseño de software que estructura una aplicación como un conjunto de servicios pequeños, autónomos e independientes, que se comunican entre sí a través de APIs. Cada microservicio está enfocado en una función específica y puede ser desarrollado, desplegado y escalado de manera independiente.  
**Ventajas de la arquitectura de microservicios**  
**1. Escalabilidad independiente**: Cada microservicio puede ser escalado de forma independiente, lo que permite optimizar el uso de recursos y mejorar el rendimiento general del sistema al escalar solo las partes que lo necesiten.  
**2. Desarrollo ágil y flexible**: Los equipos pueden trabajar en diferentes microservicios de manera simultánea, lo que acelera el desarrollo y mejora la eficiencia. Además, se pueden utilizar diferentes lenguajes de programación y tecnologías según las necesidades de cada servicio.  
**3. Mejor resiliencia**: Si un microservicio falla, el resto de la aplicación puede seguir funcionando, lo que aumenta la disponibilidad y confiabilidad del sistema. Esto hace que los sistemas basados en microservicios sean más robustos.  
**4. Despliegue y mantenimiento más fáciles**: Los microservicios pueden ser desplegados, actualizados y mantenidos de manera independiente. Esto facilita las actualizaciones sin afectar a toda la aplicación y permite ciclos de desarrollo y despliegue más rápidos.  
**5. Facilidad para implementar nuevas características**: Al estar separados en pequeños servicios, agregar o modificar funcionalidades dentro de un microservicio no suele afectar al resto de la aplicación, lo que facilita la implementación de nuevas características y la innovación constante.

### 2.3 Tecnología  
**Base de datos**
La persistencia de los datos se ha gestionado con **MongoDB Atlas**, una base de datos NoSQL alojada en la nube que garantiza escalabilidad, alta disponibilidad y un rendimiento óptimo para almacenar información como valoraciones de cursos, usuarios y estadísticas. Su modelo de documentos es ideal para manejar datos no estructurados de forma flexible y eficiente.

**Back-end**

El desarrollo del backend se ha realizado utilizando Spring Boot, un framework basado en Java que facilita la creación de microservicios escalables y eficientes. El uso de Maven como gestor de dependencias ha permitido una configuración modular y la integración de bibliotecas necesarias para el desarrollo del proyecto.

Para la ejecución de pruebas en el backend, se han implementado tests unitarios y de integración utilizando JUnit, verificando el correcto funcionamiento de las operaciones CRUD y las interacciones con el sistema de colas de mensajes. Estas pruebas aseguran que los endpoints del backend cumplan con los requisitos establecidos y sean robustos ante diferentes escenarios.

**Front-end**

El desarrollo del frontend se ha realizado utilizando React, una biblioteca de JavaScript altamente eficiente para la construcción de interfaces de usuario interactivas y dinámicas. Para mejorar la experiencia de desarrollo y la calidad de la interfaz, se ha incorporado Chakra UI, una librería de componentes que facilita la creación de interfaces accesibles y consistentes. Chakra UI proporciona una amplia gama de componentes visuales personalizables, lo que ha permitido un desarrollo rápido y con un diseño limpio y coherente en toda la plataforma.
El frontend se integra de manera centralizada, permitiendo la gestión de todos los microservicios a través de una interfaz común. La modularidad de React y Chakra UI facilita que la interfaz sea flexible y escalable, permitiendo fácilmente la inclusión de nuevas funcionalidades sin afectar la experiencia del usuario.
El frontend interactúa con el backend a través de solicitudes API, garantizando una experiencia fluida y en tiempo real. Se han implementado optimizaciones de rendimiento, como el lazy loading, para asegurar que los tiempos de carga sean mínimos, incluso con una cantidad significativa de contenido en la plataforma.

**Despliegue y comunicación**

Para asegurar la comunicación eficiente entre los microservicios, se ha implementado WebClient, una herramienta ligera y flexible para realizar solicitudes HTTP síncronas. WebClient permite que los microservicios interactúen directamente mediante peticiones y respuestas, garantizando la transferencia confiable de datos y una integración consistente entre servicios.
Por ejemplo, cuando un usuario completa un curso y se genera una valoración, el Rating-service realiza una solicitud directa mediante WebClient al servicio correspondiente para obtener o registrar la información necesaria. Este enfoque asegura que las operaciones se ejecuten de manera ordenada y predecible, facilitando la consistencia de datos en tiempo real.
El sistema se ha empaquetado utilizando Docker, encapsulando tanto las aplicaciones del backend como del frontend junto con sus dependencias en contenedores ligeros y portables. Este enfoque simplifica el proceso de despliegue, ya que cada componente del sistema puede ejecutarse en cualquier entorno compatible con Docker, garantizando consistencia y agilidad en la infraestructura.
Para la orquestación de estos contenedores, se ha utilizado Kubernetes, que gestiona el escalado automático, el balanceo de carga y la alta disponibilidad de los microservicios. Kubernetes asegura que los contenedores se distribuyan eficientemente a través de múltiples nodos y mantiene el sistema en funcionamiento incluso en caso de fallos o picos de demanda.
Gracias a la integración de WebClient, Docker y Kubernetes, la infraestructura logra mantener una arquitectura robusta y escalable, capaz de manejar las necesidades de la plataforma mientras se adapta dinámicamente a las exigencias de tráfico y solicitudes.


### 2.4 Nivel de acabado  


  
### 3. Microservicios 

**3.1 Authentication-service (José María Contreras-Cervantes y Juan Antonio García)**  
El microservicio Authentication-Service es el encargado de gestionar la autenticación y autorización de los usuarios dentro de la plataforma TeachMe. Su principal función es garantizar la seguridad en el acceso a los recursos y servicios de la aplicación, proporcionando mecanismos de autenticación basados en tokens. Además, este servicio centraliza la gestión de roles y permisos para los diferentes tipos de usuarios, asegurando una experiencia de usuario segura y fluida.

**3.2 Student-service (Rami Nakkar y Esdrick Rebolledo)**  
El microservicio de Student se encarga de gestionar la información de los estudiantes dentro de la plataforma TeachMe. Su principal función es permitir la administración de datos personales, preferencias de perfil, entre otros. Este servicio proporciona operaciones como la creación de nuevos estudiantes, actualización de información, consulta y eliminación de registros. Además, integra funcionalidades adicionales como caché para optimizar la recuperación de datos y la publicación de eventos para reflejar cambios relevantes en toda la aplicación. Su diseño asegura una experiencia eficiente y personalizada para cada usuario, alineándose con los objetivos generales de la plataforma.

**3.3 Course-service (Pedro Lopez y Jairo González)**  
El microservicio de cursos se encarga de gestionar los cursos disponibles en la aplicación. Este servicio centraliza la administración de los cursos a los que los usuarios pueden inscribirse. Además, permite a los usuarios acceder a los cursos, completarlos, y obtener un certificado que valide su progreso y conocimientos adquiridos.

**3.4 Certification-service (Julian Rotter y Lydia Payer)**  
El microservicio de Certification se encarga de generar y gestionar los certificados de los estudiantes que completan un curso en la plataforma TeachMe. Su principal función es certificar a los estudiantes por medio de la generación de un certificado en formato PDF, que se almacena de manera persistente en la base de datos a través de una URL. Este servicio incluye varias operaciones como la certificación de un estudiante, la recuperación de certificados previos y la eliminación de certificados en caso de ser necesario. Además, el servicio ofrece mecanismos de validación y control para asegurar que el proceso de certificación se realice correctamente.

**3.5 Rating-service (Daniel Molina y Lucía Pérez)**  
El microservicio de Rating se encarga de gestionar las valoraciones que los usuarios pueden dejar sobre los cursos que han completado en la plataforma. Su principal función es permitir a los usuarios calificar los cursos con una puntuación y añadir un comentario. Estos datos son utilizados para generar un promedio de valoración para cada curso, lo cual ayuda a otros usuarios a tomar decisiones informadas al elegir qué curso realizar.  
  
_Microservicio implementado en este repositorio:_ Consultar más información sobre el mismo en el apartado "Home" de la Wiki.

**3.6 Forum-service (Marta Reyes)**  
El microservicio de Foro se encarga de gestionar los foros de cada curso en el que los usuarios pueden participar dejando sus mensajes o comentarios sobre los mismos. Tiene como objetivo principal ejecutar el papel de canal de comunicación entre los usuarios para resolver dudas o hacer comentarios de cualquier tipo sobre el curso.

**3.7 API-gateway (Juan Antonio Garcia Ruiz)**