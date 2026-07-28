
Propuesta de sistema de base de datos para el registro de actividades y cambios poblacionales en la Comuna Juan de Bolívar Villegas y Martínez, organizada por comunidad y por calle

CAPÍTULO I.
 INTRODUCCIÓN
La sociedad venezolana ha venido desarrollando un proceso de transformación generador de procesos internos que han permitido cambiar la concepción de la participación ciudadana en los procesos de creación de políticas públicas, dando un salto considerable en la aplicación de modelos de gestión que nace de la esencia, de la necesidad del ciudadano común en la búsqueda de solución a sus realidades en los concejos comunales y en las comunas venezolanas. 
la información sobre la población, la organización territorial y las actividades realizadas suele gestionarse de forma dispersa, manual o en archivos digitales no estructurados. Esta situación limita la planificación, el seguimiento de proyectos y la emisión oportuna de constancias e informes dirigidos a instituciones públicas o privadas.
En este proyecto se estudiará la Comuna Juan de Bolívar Villegas y Martínez, ubicada en la parroquia Villa de Cura, Municipio Zamora, estado Aragua. Dentro de esta comuna, se seleccionará una sola comunidad para el estudio: la Comunidad de La Coromoto, con el fin de obtener un diagnóstico claro y de diseñar un sistema de base de datos aplicable primero a esta comunidad y, posteriormente, extensible al resto de la comuna.
Frente a esta realidad, se hace necesario diseñar e implementar un sistema de base de datos que permita registrar y organizar la información de la Comuna Juan de Bolívar Villegas y Martínez de manera estructurada, por comunidad y por calle, integrando datos de población y de actividades comunitarias. Este proyecto se orienta a la metodología de la investigación aplicada y al desarrollo informático, con el fin de brindar una herramienta práctica al consejo comunal.


CAPÍTULO II.
PLANTEAMIENTO DEL PROBLEMA
2.1 Descripción del problema

Definir una comuna, definir un concejo pasa por el hecho de, hablar de procesos, hablar de transformación es hablar de poder popular. En ese sentido podemos decir que una comuna es una entidad de organización sociopolítica local y autogestionaria. En su sentido más amplio en América Latina, especialmente en Venezuela, representa un espacio donde varias comunidades vecinas se unen para gestionar sus propias políticas públicas, economía y autogobierno a través de la democracia participativa y asamblearia
En la Comuna Juan de Bolívar Villegas y Martínez, la información sobre la población, la organización territorial y las actividades realizadas no se mantiene en un sistema unificado. La información se encuentra fragmentada en libretas, hojas sueltas, archivos de texto y memoria de los voceros, lo que genera duplicidad, pérdida de datos y dificultad para actualizar la población.
Además, ante la dinámica de nacimientos, decesos y migraciones internas dentro de la comuna, resulta complejo identificar cambios en la estructura poblacional sin un registro ordenado. Esta situación afecta la capacidad del consejo comunal para planificar proyectos, orientar la atención social y presentar informes coherentes.



2.2 Formulación del problema
¿Cómo diseñar e implementar un sistema de base de datos que permita registrar y monitorear las actividades comunitarias y los cambios poblacionales en la Comuna Juan de Bolívar Villegas y Martínez, organizada por comunidad y por calle?
2.3 Objetivos
Objetivo general
Diseñar e implementar un sistema de base de datos relacional para registrar y monitorear las actividades comunitarias y los cambios poblacionales en la Comuna Juan de Bolívar Villegas y Martínez, organizada por comunidad y por calle.

Objetivos específicos
1.	Caracterizar la estructura administrativa y territorial de la Comuna Juan de Bolívar Villegas y Martínez, identificando sus comunidades y calles, así como el patrón de actividades en la Comunidad de La Coromoto.
2.	Diagnosticar las necesidades de información del consejo comunal de Juan de Bolívar Villegas y Martínez.
3.	Diseñar un modelo entidad-relación que represente la organización comunal, las familias, las personas y las actividades registradas.
4.	Transformar el modelo E-R en un esquema relacional y definir tablas, atributos, claves primarias, claves foráneas y restricciones de integridad.
5.	Implementar el sistema de base de datos en un SGBD y diseñar formularios e informes básicos.
6.	Proponer un protocolo de registro y actualización de datos para el uso continuo del sistema.
2.4 Justificación
Desde el punto de vista comunitario, la propuesta permite al consejo comunal contar con una herramienta práctica para el registro, organización y consulta de la población y de las actividades, mejorando la planificación y la toma de decisiones.
Desde el punto de vista metodológico e informático, el proyecto permite aplicar procedimientos de análisis y diseño de bases de datos dentro de un contexto real, integrando investigación comunitaria con desarrollo tecnológico.
Además, el sistema diseña un modelo reproducible: una vez validado en la Comunidad de La Coromoto, puede ser extendido al resto de las comunidades de la comuna.


CAPÍTULO III.
MARCO TEÓRICO
3.1 Comuna y organización comunitaria
En el contexto venezolano, la comuna se concibe como una unidad socio-territorial integrada por comunidades y núcleos poblacionales, con capacidad de gestión y autogobierno en el ámbito local. En la Comuna Juan de Bolívar Villegas y Martínez, la organización interna se sustenta en comunidades y calles donde se ubican las familias y hogares.
Registrar la información por calle permite un mapeo geográfico más preciso, facilitando la identificación de zonas con mayores necesidades o con mayor participación en actividades.
3.2 Bases de datos y metodología
Una base de datos es un conjunto estructurado de datos que permite el almacenamiento, consulta, actualización y control de información de manera eficiente. En proyectos de investigación, el diseño de bases de datos suele seguir fases: análisis, diseño conceptual y lógico, implementación en un SGBD, seguido de pruebas y documentación.
El uso de un modelo relacional permite representar de forma clara las relaciones entre comuna, comunidad, calle, familia, persona y actividad, garantizando coherencia y facilitando búsquedas y reportes.

3.3 Investigación comunitaria
La investigación comunitaria se orienta a comprender la realidad de un colectivo desde la participación de sus miembros, utilizando herramientas como encuestas, entrevistas y grupos focales. En este proyecto, se integran técnicas de diagnóstico comunitario con procedimientos de diseño de bases de datos.


CAPÍTULO IV.
MARCO METODOLÓGICO
4.1 Tipo y diseño de investigación
•	Investigación aplicada, porque busca resolver un problema concreto del consejo comunal.
•	Investigación descriptiva-proyectiva, porque describe la situación actual y propone un sistema de base de datos.
4.2 Ámbito geográfico y unidad de estudio
El estudio se centra en la Comuna Juan de Bolívar Villegas y Martínez, ubicada en la parroquia Villa de Cura, Municipio Zamora, estado Aragua.
Dentro de esta comuna, se selecciona una única comunidad para el proyecto:
•	Comunidad de La Coromoto.
El criterio de selección se basa en la disponibilidad de información, la accesibilidad física y la disposición del consejo comunal y voceros para participar en la investigación.
4.3 Población y muestra
•	Población: todos los habitantes de la Comunidad de La Coromoto, así como los miembros del consejo comunal y voceros de calle.
•	Muestra: si no se puede censar a toda la población, se selecciona una muestra representativa de calles o viviendas para probar el sistema.
4.4 Técnicas e instrumentos de recolección de datos
•	Encuestas a familias mediante formulario de registro familiar.
•	Entrevistas a voceros.
•	Revisión documental.
•	Protocolos de registro.
4.5 Formulario de registro familiar
El formulario de registro familiar constituye el instrumento principal para la recolección de datos demográficos en cada vivienda de la Comunidad de La Coromoto, perteneciente a la Comuna Juan de Bolívar Villegas y Martínez.



Formulario de Registro Familiar
(Comuna Juan de Bolívar Villegas y Martínez – Comunidad de La Coromoto)
Nombre de la Comuna: Juan de Bolívar Villegas y Martínez
Comunidad: La Coromoto
Calle: ______________________________
Número de vivienda / casa: __________________
Fecha de registro: ____ / ____ / ______
I. Jefe o jefa de familia
•	Nombre y apellido:
•	Cédula de identidad:
•	Edad:
•	Género:
•	Teléfono fijo:
•	Teléfono móvil:
•	Parentesco con la familia:
II. Composición demográfica
•	Cantidad total de miembros:
•	Menores:
•	Adultos:
•	Adultos mayores:
•	Personas con discapacidad:
III. Datos adicionales
•	Tipo de vivienda:
•	Servicios básicos:
•	Núcleo social:
•	Observaciones:
Los datos se trasladarán a la tabla Familia y la información individual a la tabla Persona.
4.6 Fases de la investigación
1.	Diagnóstico comunitario.
2.	Análisis de requisitos.
3.	Diseño conceptual del modelo E-R.
4.	Diseño lógico y físico.
5.	Implementación.
6.	Validación y prueba.


CAPÍTULO V.
DISEÑO DEL SISTEMA DE BASE DE DATOS
5.1 Justificación del diseño
El diseño de la base de datos responde a las necesidades de gestión de la Comuna Juan de Bolívar Villegas y Martínez, con la Comunidad de La Coromoto como unidad inicial de análisis. El sistema permitirá registrar y monitorear la población, la organización territorial y las actividades comunitarias.
5.2 Entidades principales
•	Comuna.
•	Comunidad.
•	Calle.
•	Familia.
•	Persona.
•	Actividad.
5.3 Modelo entidad-relación
•	Una comuna contiene varias comunidades.
•	Una comunidad contiene varias calles.
•	Una calle contiene varias familias.
•	Una familia contiene varias personas.
•	Una actividad se realiza en una comunidad y/o calle.
5.4 Esquema relacional
Tabla Comuna
•	id_comuna
•	nombre_comuna
•	municipio
•	estado
Tabla Comunidad
•	id_comunidad
•	nombre_comunidad
•	id_comuna
Tabla Calle
•	id_calle
•	nombre_calle
•	id_comunidad
Tabla Familia
•	id_familia
•	id_calle
•	vivienda
•	nro_habitantes
•	nro_menores
•	nro_adultos
•	nro_adultos_mayores
•	nro_discapacidad
•	jefe_familia_nombre
•	jefe_familia_cedula
•	jefe_familia_telefono
•	fecha_registro
•	observaciones
Tabla Persona
•	id_persona
•	id_familia
•	cedula
•	nombre
•	edad
•	genero
•	escolaridad
•	ocupacion
•	discapacidad
•	fecha_registro
•	fecha_salida
Tabla Actividad
•	id_actividad
•	nombre
•	descripcion
•	tipo
•	fecha
•	id_comunidad
•	id_calle
•	responsable
5.5 Consultas SQL de ejemplo
•	Total de personas por calle y comunidad.
•	Familias con personas con discapacidad.
•	Actividades realizadas en La Coromoto en un período determinado.
5.6 Ventajas del diseño
•	Escalabilidad.
•	Coherencia.
•	Facilidad de consulta.
•	Control de cambios poblacionales.
 















