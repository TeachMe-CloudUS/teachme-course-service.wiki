# Informe de Proyecto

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

**1. Registro y Login**: Los usuarios pueden crear una cuenta personal para acceder a la plataforma y administrar su progreso en los cursos. El sistema de login garantiza la seguridad y la personalización de la experiencia.

**2. Gestión de Perfil**: Los usuarios disponen de un perfil donde pueden visualizar su historial de cursos y certificados obtenidos. Este espacio también permite personalizar sus intereses y preferencias de aprendizaje.

**3. Selección de Cursos**: La plataforma presenta una amplia variedad de cursos organizados por categorías, con herramientas de búsqueda y filtrado que permiten a los usuarios encontrar el curso adecuado según sus intereses y objetivos.

**4. Foros de Discusión**: Cada curso incluye un foro donde los estudiantes pueden interactuar, plantear dudas y compartir ideas con otros usuarios y con los instructores. Esta funcionalidad fomenta el aprendizaje colaborativo y la resolución de problemas.

**5. Sistema de Valoraciones**: Los usuarios pueden calificar los cursos que han realizado, proporcionando una retroalimentación valiosa para otros estudiantes. Este sistema ayuda a garantizar la calidad de los contenidos ofrecidos.

**6. Obtención de Certificados**: Al completar un curso, los estudiantes reciben un certificado digital que valida su aprendizaje y puede ser utilizado como respaldo para su inserción laboral o desarrollo profesional.
Con estas funcionalidades, TeachMe se posiciona como una solución educativa integral que no solo facilita el aprendizaje, sino que también crea un puente entre el conocimiento y el crecimiento profesional.

## 2. Descripción de la aplicación

### 2.1 Descripción general

TeachMe es una plataforma online que busca facilitar el acceso a la educación de una forma sencilla y práctica, ayudando a los usuarios a aprender nuevas habilidades y mejorar profesionalmente. Con un diseño pensado para ser fácil de usar, ofrece una variedad de herramientas que hacen que el proceso de aprendizaje sea más accesible y atractivo.

#### **Funcionalidades principales**

**1. Gestión de Usuarios**
Registro y Login: Los usuarios pueden crear una cuenta rápidamente usando su correo o redes sociales. Una vez registrados, pueden iniciar sesión y acceder a todo su contenido.

**2. Perfil Personalizado**
Perfil de Usuario: Cada usuario tiene su propio espacio donde puede ver los cursos que está haciendo, los que ha completado y los certificados que ha conseguido. 

**3. Catálogo de Cursos**
Cada curso tiene una descripción detallada, como los temas que se verán, los requisitos previos y quién lo enseña.

**4. Aprendizaje Colaborativo**
Foros y Comentarios: Cada curso tiene un foro donde los estudiantes pueden preguntar dudas, compartir ideas o hablar con los instructores. Es una buena manera de aprender con otros.
Notificaciones: El sistema envía avisos para que no te pierdas nada, como actualizaciones o mensajes relacionados con tus cursos.

**5. Certificación**
Cuando terminas un curso, recibes un certificado digital que puedes descargar y compartir, ideal para mejorar tu CV o perfil profesional.

**6. Opiniones y Recomendaciones**
Valoraciones de Cursos: Los usuarios pueden puntuar y dejar comentarios sobre los cursos que han hecho, ayudando a otros a decidir cuáles son los mejores.

#### **Usabilidad y Diseño**

TeachMe está diseñada para que cualquiera pueda usarla sin complicaciones. La interfaz es intuitiva, con menús claros y opciones fáciles de entender. Además, se adapta perfectamente a cualquier dispositivo, ya sea un ordenador, una tablet o un móvil.


#### **Público Objetivo**

TeachMe está pensada para:

1. **Estudiantes**: Personas que quieren aprender algo nuevo para mejorar en sus estudios o en la vida en general.

2. **Profesionales**: Gente que busca mejorar sus habilidades para encontrar un mejor trabajo o crecer en su carrera.

3. **Empresas**: Equipos que necesitan formar a sus empleados de una forma práctica y efectiva.

### 2.2 Arquitectura
La app está construida con una arquitectura de microservicios. Este es un estilo de diseño de software que estructura una aplicación como un conjunto de servicios pequeños, autónomos e independientes, que se comunican entre sí a través de APIs. Cada microservicio está enfocado en una función específica y puede ser desarrollado, desplegado y escalado de manera independiente.

**Ventajas de la arquitectura de microservicios**


**1. Escalabilidad independiente**: Cada microservicio puede ser escalado de forma independiente, lo que permite optimizar el uso de recursos y mejorar el rendimiento general del sistema al escalar solo las partes que lo necesiten.

**2. Desarrollo ágil y flexible**: Los equipos pueden trabajar en diferentes microservicios de manera simultánea, lo que acelera el desarrollo y mejora la eficiencia. Además, se pueden utilizar diferentes lenguajes de programación y tecnologías según las necesidades de cada servicio.

**3. Mejor resiliencia**: Si un microservicio falla, el resto de la aplicación puede seguir funcionando, lo que aumenta la disponibilidad y confiabilidad del sistema. Esto hace que los sistemas basados en microservicios sean más robustos.

**4. Despliegue y mantenimiento más fáciles**: Los microservicios pueden ser desplegados, actualizados y mantenidos de manera independiente. Esto facilita las actualizaciones sin afectar a toda la aplicación y permite ciclos de desarrollo y despliegue más rápidos.

**5. Facilidad para implementar nuevas características**: Al estar separados en pequeños servicios, agregar o modificar funcionalidades dentro de un microservicio no suele afectar al resto de la aplicación, lo que facilita la implementación de nuevas características y la innovación constante.

### 2.3 Tecnología

#### **Base de datos**

La persistencia de los datos se ha gestionado con **MongoDB Atlas**, una base de datos NoSQL alojada en la nube que garantiza escalabilidad, alta disponibilidad y un rendimiento óptimo para almacenar información como valoraciones de cursos, usuarios y estadísticas. Su modelo de documentos es ideal para manejar datos no estructurados de forma flexible y eficiente.

#### **Back-end**

El desarrollo del backend se ha realizado utilizando Spring Boot, un framework basado en Java que facilita la creación de microservicios escalables y eficientes. El uso de Maven como gestor de dependencias ha permitido una configuración modular y la integración de bibliotecas necesarias para el desarrollo del proyecto.

Para la ejecución de pruebas en el backend, se han implementado tests unitarios y de integración utilizando JUnit, verificando el correcto funcionamiento de las operaciones CRUD y las interacciones con el sistema de colas de mensajes. Estas pruebas aseguran que los endpoints del backend cumplan con los requisitos establecidos y sean robustos ante diferentes escenarios.

#### **Front-end**

El desarrollo del frontend se ha realizado utilizando React, una biblioteca de JavaScript altamente eficiente para la construcción de interfaces de usuario interactivas y dinámicas.
Para mejorar la experiencia de desarrollo y la calidad de la interfaz, se ha incorporado Chakra UI, una librería de componentes que facilita la creación de interfaces accesibles y consistentes. Chakra UI proporciona una amplia gama de componentes visuales personalizables, lo que ha permitido un desarrollo rápido y con un diseño limpio y coherente en toda la plataforma.

El frontend se integra de manera centralizada, permitiendo la gestión de todos los microservicios a través de una interfaz común. La modularidad de React y Chakra UI facilita que la interfaz sea flexible y escalable, permitiendo fácilmente la inclusión de nuevas funcionalidades sin afectar la experiencia del usuario.

Además, el frontend interactúa con el backend a través de solicitudes API, garantizando una experiencia fluida y en tiempo real. Se han implementado optimizaciones de rendimiento, como el lazy loading, para asegurar que los tiempos de carga sean mínimos, incluso con una cantidad significativa de contenido en la plataforma.

#### **Despliegue y comunicación**

Para asegurar la comunicación eficiente entre los microservicios, se ha implementado Kafka, una plataforma de mensajería distribuida que permite el manejo de flujos de datos en tiempo real. Kafka se utiliza para asegurar una comunicación asíncrona, lo que garantiza que los microservicios puedan operar de forma independiente y escalable, sin depender de una respuesta inmediata. Este sistema de mensajería es ideal para manejar grandes volúmenes de datos y mantener la integridad del sistema bajo condiciones de alta carga.

Por ejemplo, cuando un usuario completa un curso y se genera una valoración, Kafka asegura que el Rating-service reciba y procese esta información de manera eficiente, sin que el proceso de valoración afecte el rendimiento general de la plataforma. La mensajería asíncrona también mejora la fiabilidad, permitiendo que los mensajes se almacenen temporalmente en caso de que algún servicio esté inactivo, y sean procesados posteriormente.

El sistema se ha empaquetado utilizando Docker, permitiendo encapsular tanto las aplicaciones del backend como del frontend junto con sus dependencias en contenedores ligeros y portables. Este enfoque facilita el proceso de despliegue, ya que cada componente del sistema puede ser ejecutado en cualquier entorno que soporte Docker, garantizando consistencia y simplificación en la infraestructura.

Para la orquestación de estos contenedores, se ha utilizado Kubernetes, que gestiona el escalado automático, el balanceo de carga y la alta disponibilidad de los microservicios. Kubernetes se encarga de distribuir los contenedores de forma eficiente a través de múltiples nodos y asegura que el sistema sea resistente a fallos, manteniendo el servicio en funcionamiento incluso si alguno de los contenedores falla o si se necesita un aumento de capacidad.

Gracias a la integración de Kafka, Docker y Kubernetes, la infraestructura es capaz de manejar altos volúmenes de tráfico y solicitudes, mientras que mantiene una arquitectura flexible y escalable que se adapta rápidamente a las necesidades de la plataforma.


### 2.4 Descomposición en microservicios
- **Microservicio de Certificación:** Servicio encargado de gestionar los certificados que deben ser otorgados a los estudiantes por finalizar los cursos. Microservicio integrado por Jules y Lydia Payer.

- **Microservicio de Foro:** Microservicio encargado de la gestión del foro asociado a cada curso en el cual los estudiantes pueden hablar. Microservicio integrado por Marta Reyes López.

- **Microservicio de Autentitación:** Microservicio encargado de la gestión de la verificación de identidad, autorización y control de acceso de los usuarios en la plataforma. Microservicio desarrollado por Juan Antonio García Ruiz y José María Contreras-Cervantes Santos.

- **Microservicio de Cursos:** Microservicio encargado de la gestión del catálogo de cursos que ofrece la aplicación. Microservicio integrado por Pedro López Ruz y Jairo González Hernández.

- **Microservicio de Estudiantes:** Microservicio encargado de la gestión de los estudiantes logueados en la aplicación. Microservicio integrado por Rami Nakkar y Rebolledo Villalobos, Esdrick.

- **Microservicio de Rating:** Microservicio encargado de la gestión de las valoraciones que dan los estudiantes sobre los cursos. Microservicio integrado por Daniel Molina Torres y Lucía Pérez Romero.

## 3.Customer Agreement de la aplicación

**Introducción**

Este documento recoge todo lo relativo a los términos de uso del servicio que se ofrece con respecto al cliente, esto es, los términos del servicio, el plan de precios y el acuerdo de nivel de servicio (SLA) al que se compromete.

**Términos del servicio**

Estos términos de uso se regirán e interpretarán de acuerdo con las leyes de España, sin dar efecto a ningún principio de conflictos de ley.

**Aceptación de uso**

Al acceder y utilizar TeachMe, usted acepta y está de acuerdo en quedar vinculado por los términos y condiciones de uso aquí presentados. Si no está de acuerdo con estos términos, no debe acceder ni usar TeachMe.

Usted se compromete a usar TeachMe únicamente con fines legales y de una manera que no infrinja los derechos quee, restrinja o inhiba el uso y disfrute de la página web por parte de cualquier tercero.

TeachMe se reserva el derecho de modificar estos términos y condiciones en cualquier momento. El uso continuado de la página web después de dichas modificaciones constituirá su aceptación de los nuevos términos.

**Términos y objetivos**

Los usuarios son personas que buscan aprender nuevas habilidades a través de los cursos proporcionados en la plataforma TeachMe. Todo el contenido proporcionado por la plataforma TeachMe, pertenece a este mismo.

TeachMe actúa como una plataforma para enseñar a personas que buscan aprender cualidades de alto valor. No somos responsables de las acciones o comportamientos realizados por las personas de los cursos, ellas son las dueñas y responsables de sus acciones.

**Política de privacidad**

Esta política de privacidad se aplica a la página web TeachMe para dispositivos móviles que fue creada por TeachMe.SL (en adelante referida como "Proveedor de Servicios") como un servicio de Código Abierto.

**Recopilación y uso de la información**

La página web recopila información cuando la utilizas. Esta información puede incluir datos como:

- La dirección de Protocolo de Internet de tu dispositivo (por ejemplo, dirección IP).
- La fecha y hora de tu visita, el tiempo que pasas en esas páginas.
- El tiempo que pasas en la página web.
- El sistema operativo que utilizas en tu dispositivo móvil.

...y más.

El Proveedor de Servicios puede utilizar la información que proporcionas para contactarte de vez en cuando para brindarte información importante, avisos necesarios y promociones de marketing.

Para una mejor experiencia, mientras utilizas la página web, el Proveedor de Servicios puede requerir que nos proporciones cierta información personal identificable, incluyendo pero no limitándose a correo electrónico, país, idioma, número de teléfono, nombre y apellido. La información que el Proveedor de Servicios solicita será retenida por ellos y utilizada según se describe en esta política de privacidad.

El Proveedor de Servicios puede revelar Información Proporcionada por el Usuario y Recopilada Automáticamente:

- Cuando sea requerido por la ley, como para cumplir con una citación judicial, o proceso legal similar;
- Cuando crean de buena fe que la divulgación es necesaria para proteger sus derechos, proteger tu seguridad o la seguridad de otros, investigar fraude, o responder a una solicitud del gobierno;
- Con sus proveedores de servicios de confianza que trabajan en su nombre, no tienen un uso independiente de la información que les revelamos y han acordado adherirse a las reglas establecidas en esta declaración de privacidad.

**Derechos de Cancelación de Suscripción**

Los usuarios tienen el derecho de cancelar su suscripción y detener la recopilación de información personal en cualquier momento mediante la eliminación de su cuenta. Para proceder, deberán enviar un correo a TeachMe09@gmail.com.
Una vez completado este proceso, toda la información recopilada activamente cesará de inmediato. Sin embargo, ciertos datos podrán ser retenidos por el tiempo necesario para cumplir con obligaciones legales, resolver disputas o hacer cumplir los términos del acuerdo, conforme a lo establecido en nuestra Política de Privacidad.

**Política de Retención de Datos**

El Proveedor de Servicios retendrá los datos proporcionados por el usuario mientras utilices la página web y por un tiempo razonable posterior. Si desea que eliminen los datos proporcionados por el usuario que ha proporcionado a través de la página web, puede contactar a la dirección TeachMe09@gmail.com y responderán en un tiempo razonable.


**Niños**

El Proveedor de Servicios no utiliza la página web para solicitar datos o hacer marketing a niños menores de 13 años.

La página web no está dirigida a personas menores de 13 años. El Proveedor de Servicios no recopila de manera consciente información de identificación personal de niños menores de 13 años. En caso de que el Proveedor de Servicios descubra que un niño menor de 13 años ha proporcionado información personal, eliminarán esto inmediatamente de sus servidores. Si usted, como padre o tutor, es consciente de que su hijo ha proporcionado información personal, póngase en contacto con el Proveedor de Servicios (TeachMe09@gmail.com) para que puedan tomar las medidas necesarias.

**Seguridad**

El Proveedor de Servicios se preocupa por salvaguardar la confidencialidad de tu información. El Proveedor de Servicios proporciona salvaguardas físicas, electrónicas y procedimentales para proteger la información que procesa y mantiene.

**Cambios**

Esta Política de Privacidad puede ser actualizada de vez en cuando por cualquier motivo. El Proveedor de Servicios le notificará cualquier cambio en la Política de Privacidad actualizando esta página con la nueva Política de Privacidad. Se le aconseja consultar esta Política de Privacidad regularmente por cualquier cambio, ya que el uso continuado se considera aprobación de todos los cambios.

Esta política de privacidad es efectiva a partir del 1 de enero de 2025. 

**Tu Consentimiento**

Al utilizar la página web, estás dando tu consentimiento para el procesamiento de su información según se establece en esta Política de Privacidad, tanto ahora como enmendada por nosotros.

**Contacto**

Si tiene alguna pregunta sobre privacidad mientras utiliza la página web, o tiene preguntas sobre las prácticas, por favor contacte con el Proveedor de Servicios por correo electrónico en TeachMe09@gmail.com.

**Propiedad intelectual**

Todo el contenido presente en TeachMe, incluidos, entre otros, textos, gráficos, logos, iconos, imágenes, clips de audio, descargas digitales, compilaciones de datos y software, es propiedad de TeachMe o se utiliza bajo licencia y está protegido por las leyes de propiedad intelectual y derechos de autor nacionales e internacionales. La compilación de todo el contenido en TeachMe es propiedad exclusiva de TeachMe y está protegida por las leyes de derechos de autor nacionales e internacionales.

Los usuarios se comprometen a respetar todos los derechos de propiedad intelectual e industrial de TeachMe y de terceros. El uso de la página web no le otorga ningún derecho de propiedad sobre el contenido al que accede. Está prohibido modificar, copiar, distribuir, transmitir, desplegar, ejecutar, reproducir, publicar, licenciar, crear obras derivadas, transferir o vender cualquier información, software, productos o servicios obtenidos a través de TeachMe, excepto en la medida expresamente autorizada por TeachMe o por el titular de los derechos correspondientes.

TeachMe respeta la propiedad intelectual de otros. Si cree que su trabajo ha sido plagiado de una manera que constituye una infracción de derechos de autor, por favor póngase en contacto con nosotros.

**Plan de precios**

Nuestro plan de precios abarca tres posibles opciones con incremento de acceso a funcionalidades según el plan que se desee contratar. Dichas opciones son:

Usuario (alumno):

Básico

- Acceso a 1 curso.
- Límite de 1 acceso diario.
- Prioridad de soporte: baja.
- Filtros para categorías de cursos.
- Acceso a cursos iniciales.
- No incluye cursos avanzados ni certificados.
- Acceso al foro para la comunidad de estudiantes.


Avanzado (Gold)

- Todas las características del plan Básico.
- Acceso a 3 cursos.
- Hasta 6 accesos semanales.
- Prioridad de soporte: media.
- Acceso a cursos avanzados.
- Acceso a la obtención de títulos certificados.
Profesional (Platinum)

- Todas las características del plan Avanzado.
- Acceso a 5 cursos.
- Acceso ilimitado diario.
- Prioridad de soporte: alta.
- Acceso a cursos certificados.

Extra:

Curso adicional: 2,99€/usuario/mes.


![pricing](https://github.com/user-attachments/assets/622fd076-3293-4375-ac39-800b126c0994)

**Acuerdo de nivel de servicio (SLA)**

_Introducción_

Este Acuerdo de Nivel de Servicio ("SLA") entre TeachMe ("Proveedor de Servicio") y quienes usan el servicio (usuarios) establece el marco de los servicios proporcionados y los niveles de servicio esperados dentro de TeachMe.

_Descripción del servicio_

TeachMe ofrece una plataforma en línea que facilita la conexión entre individuos que buscan aumentar su educación y conocimientos, todo esto a través de los cursos proporcionados por la página de TeachMe. Los servicios incluyen los cursos ofrecidos por TeachMe, además de un foro donde puedes subir los problemas o dificultades con respecto al curso y también la posibilidad de valorar el curso para que los demás puedan tener una idea general del mismo.

**Compromisos de Nivel de Servicio**

_Disponibilidad del servicio_

El Proveedor de Servicio se compromete a asegurar una disponibilidad del 99% del servicio cada mes.

_Soporte Técnico_

El soporte técnico está disponible vía email TeachMe09@gmail.com las 24 horas, respondiendo a las solicitudes en un plazo máximo de 8 horas en días laborables y de 12 en fines de semana y festivos.

_Calidad del Servicio_

El Proveedor de Servicio garantiza que todos los cursos disponibles, han sido revisados por trabajadores cualificados pertenecientes al proveedor de servicio, la credibilidad de estos trabajadores también es avalada por el mismo. Aún con todo esto, la responsabilidad final y el acuerdo para recibir los servicios es responsabilidad exclusiva del Cliente.

_Medición del Servicio_

Los niveles de servicio serán medidos y reportados mensualmente por el Proveedor de Servicio mediante reportes de TeachMe. Los informes incluirán información sobre la disponibilidad del servicio, rendimiento del soporte técnico y cualquier incidente relevante.

**Compensaciones**

En caso de que el Proveedor de Servicio no cumpla con los compromisos de nivel de servicio especificados, el Cliente será elegible para extensiones de suscripción gratuitas, descuentos, etc... Las solicitudes de compensación deben ser presentadas dentro de las 72 horas después de haber experimentado el problema.

**Exclusiones**

Este SLA no aplica en circunstancias que estén fuera del control del Proveedor de Servicio, incluyendo, sin limitación, casos de fuerza mayor, acciones de terceros que no sean contratistas del Proveedor de Servicio, o uso indebido de la página web por parte del Cliente.

**Modificaciones al SLA**

El Proveedor de Servicio se reserva el derecho de modificar los términos de este SLA notificando al Cliente con 7 días de anticipación. La continuación del uso del servicio después de dichas modificaciones constituirá la aceptación de los nuevos términos por parte del Cliente.

**Jurisdicción y Ley Aplicable**

Este SLA se rige e interpreta de acuerdo con las leyes de España, sin dar efecto a los principios de conflictos de leyes.


## 4.Microservicio Course-service

### 4.1 Descripción

**El microservicio de cursos** se encarga de gestionar los cursos disponibles en la aplicación. Este servicio centraliza la administración de los cursos a los que los usuarios pueden inscribirse. Además, permite a los usuarios acceder a los cursos, completarlos, y obtener un certificado que valide su progreso y conocimientos adquiridos.

El course-service ofrece las siguientes funcionalidades:

1. **Listar los cursos**: Muestra a los usuarios un listado de todos los cursos disponibles en la plataforma, incluyendo detalles como el título, descripción, categoría, duración, nivel, y otros atributos clave.

2. **Obtener cursos por categoría**: Filtra y muestra cursos según su categoría específica. Esto facilita al usuario la búsqueda de cursos que se relacionen con sus intereses.

3. **Crear un curso**: El administrador puede agregar nuevos cursos a la plataforma, especificando toda la información necesaria como nombre, descripción, categoría, nivel y duración.

4. **Actualizar un curso**: Permite al administrador la modificación de ciertos campos de un determinado curso, como duración, nivel y categoría.

5. **Eliminar un curso**: Permite al administrador la eliminación de cursos para que no puedan ser accesibles para el usuario.

En la lógica interna del microservicio se realiza una comunicación síncrona con otros módulos de la aplicación y está diseñado para integrarse en la arquitectura general de TeachMe, contribuyendo a la experiencia del usuario a la hora de proporcionar un servicio eficiente a la hora de que los usuarios puedan acceder y consumir los cursos disponibles en la aplicación.

### 4.2 Nivel de acabado y evidencias

El nivel de acabado del **Course-service** está dirigido al nivel de hasta **9 puntos**, ya que se han desarrollado tanto las funcionalidades básicas como las características avanzadas definidas en los requisitos del proyecto.

### Funcionalidades básicas

Se ha implementado un sistema **CRUD** completo, que permite gestionar las valoraciones de manera eficiente:

* **GET**: Permite consultar todos los cursos creados en la aplicación, así como obtener un curso específico mediante su identificador. También permite obtener un listado de cursos según la categoría especificada.

* **POST**: El administrador puede crear un nuevo curso indicando campos como nombre, descripción, categoría, duración y nivel. De manera automática se asignan los videos de youtube a ese curso.

* **UPDATE**: Permite al administrador actualizar un curso existente, ya sea para actualizar la categoría, duración y Level.

* **DELETE**: Permite realizar la eliminación de cursos por parte del administrador.

### Justificación funcionalidades básicas del microservicio

#### Definir entidad Curso
- En el fichero [Course.java](https://github.com/TeachMe-CloudUS/teachme-course-service/blob/main/courseservice/src/main/java/us/cloud/teachme/courseservice/model/Course.java) se define la entidad Curso, que incluye los atributos necesarios para representar un curso de manera detallada. Estos atributos son: el nombre, la descripción, y la categoría del curso, con sus respectivas validaciones; además de la fecha de creación y modificación del curso, su duración, nivel, lista de videos y, finalmente, su valoración.

![image](https://github.com/user-attachments/assets/293e8ad9-02ee-44ee-b76e-9480b1e9e9be)

En el archivo [level.java](https://github.com/TeachMe-CloudUS/teachme-course-service/blob/main/courseservice/src/main/java/us/cloud/teachme/courseservice/model/Level.java) se define una enumeración que establece los valores posibles para el atributo nivel del curso, los cuales son: beginner (principiante), advanced (avanzado) y professional (profesional).

![image](https://github.com/user-attachments/assets/0badd6a4-2b01-425f-83f6-bdf9e5af50c6)

Por último, en [Video.java](https://github.com/TeachMe-CloudUS/teachme-course-service/blob/main/courseservice/src/main/java/us/cloud/teachme/courseservice/model/Video.java) se define la entidad Video, que incluye los campos que componen un video dentro del curso, tales como: ID, titulo, descripción y URL.

![image](https://github.com/user-attachments/assets/700c266b-00b1-46de-8a1e-6c63afef9906)

#### Funcionalidad 1: Listar Cursos
Este requisito consiste en devolver todos los cursos creados.

![image](https://github.com/user-attachments/assets/37a17307-e599-4f54-a5a5-110c053ea2b4)

Esta imagen corresponde al método del controlador en la carpeta [CourseController](https://github.com/TeachMe-CloudUS/teachme-course-service/blob/main/courseservice/src/main/java/us/cloud/teachme/courseservice/controller/CourseController.java), que permite obtener todos los cursos al ejecutar "getAllCourse" el cual es una función del servicio CourseService alojado en [CourseService](https://github.com/TeachMe-CloudUS/teachme-course-service/blob/main/courseservice/src/main/java/us/cloud/teachme/courseservice/service/CourseService.java).

#### Funcionalidad 2: Listar Cursos por ID
Este requisito consiste en devolver el curso cuyo id corresponda al pasado por parámetro.

![image](https://github.com/user-attachments/assets/d552fd3a-fd5e-42c5-836f-15869b59241b)

Esta imagen corresponde al método del controlador en la carpeta [CourseController](https://github.com/TeachMe-CloudUS/teachme-course-service/blob/main/courseservice/src/main/java/us/cloud/teachme/courseservice/controller/CourseController.java), que permite obtener el curso al ejecutar "getCourseByID" el cual es una función del servicio CourseService alojado en [CourseService](https://github.com/TeachMe-CloudUS/teachme-course-service/blob/main/courseservice/src/main/java/us/cloud/teachme/courseservice/service/CourseService.java).

#### Funcionalidad 3: Listar Cursos por Categoria
Este requisito consiste en devolver los cursos cuya categoría corresponda al pasado por parámetro.
![image](https://github.com/user-attachments/assets/6306421f-3ba9-43f0-8450-f89dce04416a)

Esta imagen corresponde al método del controlador en la carpeta [CourseController.java](https://github.com/TeachMe-CloudUS/teachme-course-service/blob/main/courseservice/src/main/java/us/cloud/teachme/courseservice/controller/CourseController.java), que permite obtener el curso al ejecutar "getCourseByCategory" el cual es una función del servicio CourseService alojado en [CourseService.java](https://github.com/TeachMe-CloudUS/teachme-course-service/blob/main/courseservice/src/main/java/us/cloud/teachme/courseservice/service/CourseService.java).

#### Funcionalidad 4: Crear Cursos
Este requisito establece la necesidad de permitir la creación de nuevos cursos, asegurándose de que únicamente los administradores estén autorizados para realizar esta acción.

![image](https://github.com/user-attachments/assets/9d3685f8-c24a-478b-bf2a-32f16466847f)

Esta imagen corresponde al método del controlador en la carpeta [CourseController](https://github.com/TeachMe-CloudUS/teachme-course-service/blob/main/courseservice/src/main/java/us/cloud/teachme/courseservice/controller/CourseController.java), que permite crear un curso si el usuario es administrador. Para ello en primer lugar elimina los espacios del token jwt pasado por parámetro y obtine el userid llamando al método extractUserId en la carpeta [/courservice/service/Userservice.java](https://github.com/TeachMe-CloudUS/teachme-course-service/blob/main/courseservice/src/main/java/us/cloud/teachme/courseservice/service/UserService.java)

![image](https://github.com/user-attachments/assets/d2863a04-e026-4a7c-bf52-82b4658e21e3)

En este método comprueba de nuevo que el formato del token sea correcto, posteriormente descodifica el token y a partir del payload obtiene el userId
Tras esto se llama a la función getUserRoleById en [/courservice/service/Userservice.java](https://github.com/TeachMe-CloudUS/teachme-course-service/blob/main/courseservice/src/main/java/us/cloud/teachme/courseservice/service/UserService.java) donde obtenemos el rol del usuario obtenido.

![image](https://github.com/user-attachments/assets/5b4020ce-1b51-4a3e-b5ac-c573d8ebbb15)

El método realiza una consulta al microservicio de autenticación al método que devuelve el rol del usuario.
Si obtenemos el rol, el controlador comprueba que dicho rol es del administrador y procedemos a realizar la consulta de videos a través de la función searchVideos en [Videoservice](https://github.com/TeachMe-CloudUS/teachme-course-service/blob/main/courseservice/src/main/java/us/cloud/teachme/courseservice/service/VideoService.java).

![image](https://github.com/user-attachments/assets/80d61c22-3e02-4346-95ac-89ea884df7a3)

En este método se realiza una llamada a la API de Youtube para obtener los videos asociados a la descripción pasada por parámetro. Además como se puede observar, se ha implementado una cache para que si se realiza posteriormente una consulta de videos con una descripción relacionada ponga esos videos antes de llamar a la API.

Si la llamada ha sido exitosa se obtiene los video y se guarda el cursos con los atributos correctos.

Si durante la ejecución de este método se produce un fallo, el patrón Circuit breaker entrará en acción devolviendo el mensaje de error necesario.

#### Funcionalidad 5: Actualizar Cursos
Este requisito consiste en actualizar cursos comprobando que sea el administrador el que lo haga dado un ID.

![image](https://github.com/user-attachments/assets/2f6b0387-2896-4b6b-ba90-4e07912f96ac)

Esta imagen corresponde al método del controlador en la carpeta [/controller/CourseController](https://github.com/TeachMe-CloudUS/teachme-course-service/blob/main/courseservice/src/main/java/us/cloud/teachme/courseservice/controller/CourseController.java), que permite actualizar un curso si el usuario es administrador. El flujo es el mismo al de crear un curso donde se llama a los métodos para obtener el id de usurio y posteriormente obtener el rol y comprobar que es administrador.
Si es administrador actualiza el curso con los atributos correctos.

#### Funcionalidad 6: Actualizar valoración
Este requisito actualiza el atributo de valoración del curso cuyo id sea igual del parámetro de entrada. Esta funcionalidad es llamada por el microservicio de Rating a la hora de que cuando se publiquen nuevos ratings se actualicen de forma automática en el curso.
![image](https://github.com/user-attachments/assets/60423d02-69c4-4fe8-806c-9ac7ce5fd994)

Esta imagen corresponde al método del controlador en la carpeta [/controller/CourseController](https://github.com/TeachMe-CloudUS/teachme-course-service/blob/main/courseservice/src/main/java/us/cloud/teachme/courseservice/controller/CourseController.java), que permite actualizar la valoración de un curso. Este método está pensado para ser utilizado por el microservicio de Rating.

#### Funcionalidad 7: Eliminar Cursos
Este requisito consiste en eliminar cursos comprobando que sea el administrador el que lo haga dado un ID.

![image](https://github.com/user-attachments/assets/b9688b86-d279-4f7d-bab9-dca6b005a908)

Esta imagen corresponde al método del controlador en la carpeta [/controller/CourseController](https://github.com/TeachMe-CloudUS/teachme-course-service/blob/main/courseservice/src/main/java/us/cloud/teachme/courseservice/controller/CourseController.java), que permite eliminar un curso si el usuario es administrador. El flujo es el mismo al de crear un curso donde se llama a los métodos para obtener el id de usuario y posteriormente obtener el rol y comprobar que es administrador.
Si es administrador elimina el cursos con los atributos correctos.

### Características básicas del microservicio

#### La API debe tener un mecanismo de autenticación

Se emplea un token que se valida mediante la API Gateway. A partir de este token, se obtiene el userId utilizando el método extractUserId(String token) localizado en el archivo [UserService.java](https://github.com/TeachMe-CloudUS/teachme-course-service/blob/main/courseservice/src/main/java/us/cloud/teachme/courseservice/service/UserService.java). 
Con el userId extraído, se realizan verificaciones de seguridad para asegurar que unicamente el administrador sea que ejecuta las operaciones PUT, POST o DELETE .

#### Debe estar desplegado y ser accesible desde la nube

Nuestro servicio ha sido desplegado utilizando Microsoft Dev Box, servicio de Azure para entornos de desarrollo que garantiza un rendimiento óptimo, escalabilidad y seguridad.

#### La API debe ser accesible en una dirección bien versionada
La dirección del recurso es "/api/v1/courses".

#### Se debe tener una documentación de todas las operaciones de la API incluyendo las posibles peticiones y las respuestas recibidas. 

Se ha implementado Swagger para este propósito. Dado que se trata de uno de los requisitos avanzados, su evidencia puede verse en la siguiente URL:
http://localhost:8081/swagger-ui/index.html#/
En el frontend se encuentra la llamada en \src\pages\Swagger.tsx. Asimismo, es accesible desde el botón agregado en frontend, visualizándose de la siguiente manera:
AÑADIR FOTO SWAGGER

#### Debe tener persistencia utilizando MongoDB u otra base de datos no SQL

Se ha utilizado MongoDB Atlas como base de datos.

#### Deben validarse los datos antes de almacenarlos en la base de datos

Para garantizar la integridad y consistencia de los datos, hemos utilizado los paquetes de **Jakarta Validation** para definir y aplicar las reglas de negocio directamente en las entidades del modelo. De este modo, nuestro servicio se asegura que los datos cumplen con los requisitos antes de proceder con su almacenamiento.

![image](https://github.com/user-attachments/assets/d14cbe28-e373-4adb-8e15-c065c7815521)

En nuestro caso hemos establecido que tanto el nombre, descripción, categoría, duración y nivel sean obligatorios. Además tanto para el Name y la Descripción hemos limitado su numero de caracteres. Esto se puede ver en [/model/Course.java](https://github.com/TeachMe-CloudUS/teachme-course-service/blob/main/courseservice/Dockerfile)

Por otro lado, para comprobar que los datos introduccidos en el controller sean validos hemos utilizado la anotación @Valid que proporciona jakarta que devuelve una excepción si los datos introducidos no cumple con las reglas anteriores.

![image](https://github.com/user-attachments/assets/09afc4c8-9fd2-4e23-96b9-72ebe8428462)

Esta imagen en un ejemplo de la utilización del el @Valid en el método de actualización de cursos del controller.

También hemos especificado dentro del service de creación de cursos, la comprobación de que un curso no se pueda crear si hay otro con el mismo nombre.

![image](https://github.com/user-attachments/assets/5afe36f6-1d2e-4f0c-82b7-626c2ee3c6b1)

#### Se debe utilizar gestión del código fuente y mecanismos de integración continua
Para la gestión del código, se ha hecho uso de un repositorio de github: **Teachme-CloudUS/teachme-course-service**. Además, se utiliza una estructura de ramas basada en GitFlow, que incluye las siguientes ramas: main, hotfix, release, develop y feat.

![image](https://github.com/user-attachments/assets/a7c336a9-c420-4b42-a1c4-26091df89a23)

Además, se emplea GitHub Actions para implementar la integración continua. Esto está configurado en la carpeta .github/workflows, donde se encuentran dos archivos: ci.yml.

#### Debe haber definida una imagen Docker del proyecto 

En la raíz del proyecto se encuentra un archivo llamado [Dockerfile](https://github.com/TeachMe-CloudUS/teachme-course-service/blob/main/courseservice/Dockerfile). Este archivo de texto contiene una serie de instrucciones que Docker sigue para crear una imagen. Estas instrucciones definen el entorno necesario, las dependencias requeridas y los pasos específicos para ensamblar y configurar la aplicación dentro de un contenedor.

<img src="https://github.com/user-attachments/assets/13230b3b-f6b2-4ccb-b73e-9ac560d50e42" alt="image" width="300">
<img src="https://github.com/user-attachments/assets/5045c479-0c33-40cb-9987-2657451c208f" alt="image">

#### Pruebas de Componente para el Código del Backend
Para asegurar la calidad y el correcto funcionamiento del código del backend, hemos implementado pruebas de componente. Estas pruebas se encuentran en las siguientes clases de pruebas unitarias: [CourseComponentTest.java](https://github.com/TeachMe-CloudUS/teachme-course-service/blob/main/courseservice/src/test/java/us/cloud/teachme/courseservice/CourseComponentTest.java) y
[CourseserviceApplicationTests.java](https://github.com/TeachMe-CloudUS/teachme-course-service/blob/main/courseservice/src/test/java/us/cloud/teachme/courseservice/CourseserviceApplicationTests.java).
En estas clases, hemos definido diversos métodos de prueba para verificar el comportamiento de las clases implementadas en diferentes escenarios, tanto positivos como negativos. Estas pruebas aseguran que cada componente del sistema funcione correctamente y maneje adecuadamente los casos de uso esperados y los errores.
![image](https://github.com/user-attachments/assets/e11dbaf1-182a-4f44-bd3e-ff26556abbfb)

#### Pruebas de integración con la base de datos

El archivo [CourseServiceIntegrationTest.java](https://github.com/TeachMe-CloudUS/teachme-course-service/blob/main/courseservice/src/test/java/us/cloud/teachme/courseservice/CourseServiceIntegrationTest.java) se encuentra implementada las pruebas de integración que verifica el comportamiento del servicio de cursos en un entorno de prueba. Utiliza Testcontainers para proporcionar una instancia de MongoDB en contenedores, lo que permite realizar pruebas de integración con una base de datos real sin afectar la base de datos de producción. La clase está anotada con `@SpringBootTest` para cargar el contexto completo de la aplicación y `@ActiveProfiles("test")` para utilizar el perfil de configuración de pruebas. Se inyecta el repositorio de cursos (CourseRepository) para interactuar con la base de datos durante las pruebas. 

En resumen, la clase contiene varios métodos de prueba que validan la creación, actualización, eliminación y búsqueda de cursos, asegurando que las operaciones de persistencia funcionen correctamente.

![image](https://github.com/user-attachments/assets/eb53a370-13c0-4dbd-b943-8ce30eb1766c)

## Características avanzadas del microservicios

### Implementar un frontend con rutas y navegación

En el archivo [routes.ts](https://github.com/TeachMe-CloudUS/teachme-frontend/blob/main/src/constants/routes.ts) hemos definido las rutas de la aplicación utilizando un enumerado llamado [AppRoute]. Este enumerado contiene todas las rutas importantes de la aplicación relacionada con nuestro microservicio de cursos, como la lista de cursos, los detalles de un curso específico, y más.

![image](https://github.com/user-attachments/assets/3433864f-dc51-4a64-a883-6c940db52d8d)

En el archivo [App.tsx]https://github.com/TeachMe-CloudUS/teachme-frontend/blob/main/src/App.tsx, hemos configurado las rutas utilizando React Router. Cada ruta está protegida por un componente ProtectedRoute que asegura que solo los usuarios autenticados puedan acceder a ciertas páginas, como las páginas de los cursos.

![image](https://github.com/user-attachments/assets/4408c080-542c-4702-9a95-ebb2ea284d7b)

### Implementar cachés

Hemos implementado un sistema de caché en nuestro servicio para mejorar el rendimiento y reducir la carga en las API externa de Youtube. Para dicha implementación, hemos utilizado Caffeine, una biblioteca de caché en memoria para Java para la gestión de la caché. 
Esta implementación se puede encontrar en los archivos [VideoService.java](https://github.com/TeachMe-CloudUS/teachme-course-service/blob/main/courseservice/src/main/java/us/cloud/teachme/courseservice/service/VideoService.java) y [CacheInspector.java](https://github.com/TeachMe-CloudUS/teachme-course-service/blob/main/courseservice/src/main/java/us/cloud/teachme/courseservice/service/CacheInspector.java), ubicados en el directorio src/main/java/service.

En VideoService.java hemos usado la anotación @Cacheable de Spring en un método llamado searchVideo de modo que nos permite almacenar en caché los resultados de las búsquedas de videos. 

![image](https://github.com/user-attachments/assets/c0fae90e-1ca9-450c-8743-66cd20ef29d1)

Además, la caché se identifica con el nombre "videosCache" y utiliza el término de búsqueda como clave para asegurar que las búsquedas repetidas con el mismo término se sirvan desde la caché. Con esto se reduce el número de solicitudes a la API de Youtube lo que produce una mejora del rendimiento.

![image](https://github.com/user-attachments/assets/addb8114-88c6-4283-a628-e34cd59e94f5)

Por otro lado, en el archivo CacheInspector.java hemos implementado un servicio que permite inspeccionar el contenido de las cachés. Este servicio utiliza CacheManager para acceder a las cachés configuradas en la aplicación.

![image](https://github.com/user-attachments/assets/388e9ca8-4c01-413c-a978-ca1467793225)

### Consumir API externa

Hemos implementado el consumo de una API externa, que en nuestro caso ha sido la **API de YouTube**, para buscar y obtener videos relacionados con cada curso. Esta implementación se encuentra en el archivo  [VideoService.java](https://github.com/TeachMe-CloudUS/teachme-course-service/blob/main/courseservice/src/main/java/us/cloud/teachme/courseservice/service/VideoService.java), ubicado en el directorio [service](https://github.com/TeachMe-CloudUS/teachme-course-service/tree/main/courseservice/src/main/java/us/cloud/teachme/courseservice/service).

En el archivo VideoService, hemos utilizado WebClient de Spring para realizar solicitudes HTTP a la API de YouTube. Para ello, el WebClient se configura con la base URL de la API de YouTube (https://www.googleapis.com/youtube/v3) y se inyecta mediante el constructor de la clase VideoService.
Dicha clave de la API de YouTube se obtiene de las propiedades de la aplicación mediante la anotación @Value("${youtube.api.key}").

![image](https://github.com/user-attachments/assets/52467c05-9f1e-4786-9e79-33389a193111)

### Implementar el patrón "Circuit breaker"
Para la implementación del Circuit breaker hemos hecho uso de paquete **resilence4j**, aplicado sobre el método de creación de cursos, para que actue en el caso de que la API de Youtube deje de funcionar. En primer lugar hemos especificado los atributos necesarios para configurarlo, desde el tiempo de ejecución del circuit breaker hasta el número de llamadas necesarias para su ejecución.

![image](https://github.com/user-attachments/assets/9f006d9f-569c-4660-bac0-452670544aa1)

Posteriormente se añade el @CircuitBreaker, como hemos visto anteriormente, en el controlador de creación de cursos y se añade el controllerFlashback dentro de [/controller/CourseController.java](https://github.com/TeachMe-CloudUS/teachme-course-service/blob/main/courseservice/src/main/java/us/cloud/teachme/courseservice/controller/CourseController.java), que en caso de activarse el circuit breaker aparecerá en pantalla un error indicando la activación del mismo y el motivo.

![image](https://github.com/user-attachments/assets/55d350f0-defb-42a2-b4f6-4f943e05b551)

### Implementar un mecanismo de autenticación y autorización basado en JWT

Para la implementación del mecanismo de autenticación y autorización basado en JWT, hemos seguido el sistema utilizado en la creación, actualización y eliminación de cursos visto anteriormente. La idea es restringir el acceso a usuarios cuyo rol no sea administrador. Para ello, realizamos un método para obtener el id del usuario autenticado, que esta encapsulado en el token JWT pasado por parámetro. Una vez obtenido el id, haciendo uso de otro método obtenemos la información del usuario, de donde obtenemos su rol. Si dicho rol es ADMIN se le permite realizar la acción y si no lo es se deniega.
La implementación de este mecanismo se puede ver en [/controller/CourseController.java](https://github.com/TeachMe-CloudUS/teachme-course-service/blob/main/courseservice/src/main/java/us/cloud/teachme/courseservice/controller/CourseController.java)

![image](https://github.com/user-attachments/assets/e0054517-66a9-4ade-97cb-93c6cc9a67dc)


## Análisis de Esfuerzos
(url del Clockfy)




