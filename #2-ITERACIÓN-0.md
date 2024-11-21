# Iteración 0

## 1. Introducción

Para saber exactamente en que consiste esta práctica, primero hacemos una breve investigación de los siguientes conceptos:

- Creación de un mapa de datos.

  > Un **mapa de datos** expone dónde se guardan y cómo están relacionados los distintos tipos de metadatos de un proyecto.

- Identificación de todos los metadatos posibles a los tres niveles de abstracción.

  > Los **metadatos** son información específica sobre un archivo o recurso.
  >
  > Los **niveles de abstracción** son formas de organizar los metadatos según quién los necesita y para qué:
  >
  > - **<u>Glosario de Negocios (Nivel alto de abstracción)</u>:** Campos que definen y gestionan los términos importantes del negocio. Engloba campos como cliente, producto o ventas.
  >
  > - **<u>Catálogo de Datos (Nivel medio de abstracción)</u>:** Campos que documentan las fuentes, repositorio y acceso a los datos. Engloba campos como el nombre del repositorio, ubicación de los datos o descripción del repositorio. 
  >
  > - **<u>Diccionario de Datos (Nivel bajo de abstracción)</u>:** Campos técnicos que describen cómo están estructurados los datos en el sistema. Engloba campos como el nombre de la tabla o el número de columnas/atributos.

MDX funcionará como una base de datos central donde se guardará toda la información relacionada con los **usuarios**, los **tipos de usuarios**, los **datos** que manejan, los **procesos de negocio** en los que participan y, lo más importante, los **metadatos asociados** a estos elementos. Así, cada activo de datos de la organización estará vinculado a los procesos en los que interviene y a los usuarios responsables.



## 2. Objetivo

Desplegar una herramienta específica para guardar todos los metadatos necesarios para la empresa, mediante un desarrollo ad-hoc con funcionalidad básica, es decir, mediante una solución creada específicamente para resolver este problema puntual que sólo incluye las funciones mínimas necesarias para cumplir este propósito. Esta herramienta se llamará Metadata Management & Explorer (MDX).



## 3. Funcionalidades del sistema

El sistema debe, de forma general, llevar a cabo las siguientes funcionalidades:

| **Nombre**                          | **Descripción**                                              |
| ----------------------------------- | ------------------------------------------------------------ |
| **Mapa de Activos de Datos**        | Crear un mapa que muestre dónde se almacenan los datos y cómo están conectados los repositorios. |
| **Procesos de Negocio**             | Documentar en qué procesos se usan los datos y cómo afectan a las operaciones. |
| **Requisitos de Datos**             | Identificar los datos necesarios para cada proceso de negocio y describirlos junto a sus fuentes. |
| **Asignación de Responsabilidades** | Especificar quiénes son los responsables de gestionar y usar los datos en los proyectos. |
| **Clasificación de Datos**          | Clasificar los datos en categorías como confidenciales o no confidenciales. |
| **Dominios de Datos**               | Agrupar los datos en grandes áreas como RRHH o Contabilidad. |
| **Permisos de Acceso**              | Gestionar quién puede acceder a los datos, facilitando la comunicación entre propietarios y usuarios. |
| **Creación de Metadatos**           | Generar metadatos de negocio, técnicos y operativos para documentar los datos. |
| **Solicitudes y Alertas**           | Implementar un sistema de solicitudes y alertas para gestionar el acceso a los datos. |
| **Conexiones a Repositorios**       | Gestionar las conexiones a bases de datos mediante conectores como JDBC u ODBC. |
| **Descripción de Datos**            | Documentar los datos en niveles conceptual, lógico y físico. |
| **Ciclo de Vida del Dato y Linaje** | Describir el ciclo de vida del dato, rastreando su creación y flujo en los sistemas. |



## 4. Tipos de Usuario

| ID     | Nombre                           | Descripción                                                  |
| ------ | -------------------------------- | ------------------------------------------------------------ |
| **PD** | **Propietario de los Datos**     | Son responsables de que los datos estén siempre actualizados, deciden qué se aprueba y qué no, y gestionan los proyectos. |
| **ID** | **Implicados en los Datos**      | Colaboran en los proyectos de datos, proponiendo datos y metadatos, y ayudan en el proceso de aprobación. |
| **GS** | **Gestores de Seguridad**        | Controlan quién puede acceder a los datos y metadatos, siguiendo las políticas de seguridad de la organización. |
| **GC** | **Gestores de Calidad de Datos** | Se encargan de medir y evaluar la calidad de los datos y generar informes sobre estos. |
| **UM** | **Usuarios de Metadatos**        | Pueden ver y usar los metadatos permitidos para hacer su trabajo, como desarrollar aplicaciones o realizar análisis. |
| **S**  | **Servidor**                     | Procesa, valida, y almacena los datos y las acciones solicitadas por los usuarios, asegurando el cumplimiento de políticas de seguridad y manteniendo la integridad del sistema. |



## 5. Requisitos no Funcionales (RNF)

| Nombre                             | Descripción                                                  |
| ---------------------------------- | ------------------------------------------------------------ |
| **Multidispositivo**               | Se debe poder usar la aplicación en diferentes dispositivos (móvil, escritorio, web). |
| **Arquitectura Cliente/Servidor**  | Se debe seguir un formato cliente/servidor para soportar múltiples usuarios y dispositivos. |
| **Mantenibilidad y Escalabilidad** | Debe ser fácil de mantener y de escalar para futuros clientes y usos. |



## 6. Requisitos Funcionales (RF)

Dado que como requisito no funcional se establece que utilicemos arquitectura cliente/servidor, hemos desglosado cada requisito funcional en dos partes, la parte que sería de uso exclusivo del cliente/usuario, y la parte que sería de uso exclusivo del servidor.

De esta forma, extraemos los siguientes requisitos, separados por cliente y servidor:

### Cliente

| **ID**    | **Nombre**                                 | **Usuario** | **Descripción**                                              |
| --------- | ------------------------------------------ | ----------- | ------------------------------------------------------------ |
| **RFC1**  | **Configurar proyectos**                   | PD          | El usuario crea proyectos para organizar los datos de la empresa. |
| **RFC2**  | **Incorporar colaboradores**               | PD          | El usuario añade colaboradores a los proyectos, definiendo niveles de acceso. |
| **RFC3**  | **Clasificar y categorizar datos**         | PD          | El usuario clasifica y organiza los datos en categorías.     |
| **RFC4**  | **Seleccionar orígenes de datos**          | PD          | El usuario selecciona orígenes de datos para los proyectos.  |
| **RFC5**  | **Aprobar o rechazar flujos de trabajo**   | PD          | El usuario aprueba o rechaza propuestas de otros colaboradores. |
| **RFC6**  | **Asignar tareas**                         | PD          | El usuario asigna tareas a colaboradores mediante un sistema de tickets. |
| **RFC7**  | **Finalizar proyectos**                    | PD          | El usuario da por terminado un proyecto cuando todas las tareas se han completado. |
| **RFC8**  | **Proponer datos para el mapa**            | ID          | El usuario sugiere datos nuevos para el mapa de datos de la empresa. |
| **RFC9**  | **Proponer metadatos**                     | ID          | El usuario propone descripciones para los datos.             |
| **RFC10** | **Descubrir datos en los repositorios**    | ID          | El usuario explora los repositorios para encontrar datos útiles. |
| **RFC11** | **Solicitar informes de calidad de datos** | ID          | El usuario solicita informes sobre la calidad de los datos.  |
| **RFC12** | **Administrar permisos de acceso**         | GS          | El usuario define quién puede acceder a los datos según políticas de seguridad. |
| **RFC13** | **Realizar mediciones de calidad**         | GC          | El usuario ejecuta evaluaciones de calidad de los datos.     |
| **RFC14** | **Realizar evaluaciones de calidad**       | GC          | El usuario verifica si los datos cumplen con los estándares de calidad. |
| **RFC15** | **Generar informes de calidad**            | GC          | El usuario genera reportes con los resultados de las evaluaciones de calidad. |
| **RFC16** | **Acceder a los metadatos**                | UM          | El usuario consulta los metadatos y la información sobre la trazabilidad de los datos. |

### Servidor

| **ID**    | **Nombre**                                               | **Descripción**                                              |
| --------- | -------------------------------------------------------- | ------------------------------------------------------------ |
| **RFS1**  | **Procesar configuración de proyectos**                  | El servidor procesa y registra los proyectos creados, gestionando la información para su almacenamiento seguro. |
| **RFS2**  | **Gestionar permisos de colaboradores**                  | El servidor valida y almacena los colaboradores y sus permisos asociados a cada proyecto. |
| **RFS3**  | **Validar clasificación de datos**                       | El servidor valida y guarda las clasificaciones de datos según las políticas de seguridad. |
| **RFS4**  | **Conectar a orígenes de datos**                         | El servidor valida y conecta de manera segura a los orígenes de datos seleccionados. |
| **RFS5**  | **Confirmar aprobación o rechazo**                       | El servidor procesa y guarda los resultados de aprobación o rechazo. |
| **RFS6**  | **Enviar y actualizar tareas**                           | El servidor recibe las asignaciones de tareas y distribuye a los colaboradores asignados. |
| **RFS7**  | **Confirmar cierre de proyectos**                        | El servidor valida y registra el estado de finalización del proyecto. |
| **RFS8**  | **Validar y registrar datos propuestos**                 | El servidor valida y almacena los datos propuestos en el sistema. |
| **RFS9**  | **Registrar metadatos propuestos**                       | El servidor valida y guarda los metadatos en el sistema.     |
| **RFS10** | **Procesar descubrimiento de datos en los repositorios** | El servidor ejecuta la búsqueda en los repositorios y devuelve los resultados. |
| **RFS11** | **Procesar solicitud de informe de calidad**             | El servidor procesa y almacena la solicitud hecha para obtener un informe de calidad. |
| **RFS12** | **Controlar y aplicar permisos de acceso**               | El servidor valida y aplica los permisos de acceso según las políticas de la organización. |
| **RFS13** | **Procesar mediciones de calidad**                       | El servidor registra y procesa las evaluaciones de calidad solicitadas. |
| **RFS14** | **Procesar evaluación de calidad**                       | El servidor valida y guarda los resultados de las evaluaciones de calidad realizadas. |
| **RFS15** | **Almacenar informes de calidad**                        | El servidor almacena los informes generados y permite el acceso autorizado. |
| **RFS16** | **Proveer acceso a los metadatos**                       | El servidor permite el acceso a los metadatos, y registra y mantine actualizada la trazabilidad de los datos. |



## 7. Casos de Uso (CDU)

Transformando los requisitos funcionales extraídos, determinamos los siguientes casos de uso del cliente y del servidor:

### Cliente

| **ID**        | **Nombre**                                | **Descripción**                                              | Requisitos Funcionales                                       |
| ------------- | ----------------------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| **CDU.PD.01** | **Configurar y organizar proyectos**      | Son RF que tienen en común la adición de parámetros del proyecto, su configuración, sus colaboradores, las categorías de los datos, o el origen de los datos. | - **RFC1:** Configurar proyectos<br/>- **RFC2:** Incorporar colaboradores<br/>- **RFC3:** Clasificar y categorizar datos<br/>- **RFC4:** Seleccionar orígenes de datos |
| **CDU.PD.02** | **Control de trabajo y tareas**           | Son RF que tienen en común el control del trabajo y de las tareas, pudiendo aprobar o rechazar las propuestas de los colaboradores, asignar tareas a un colaborador o finalizar proyectos. | - **RFC5:** Aprobar o rechazar flujos de trabajo<br />- **RFC6:** Asignar tareas<br/>- **RFC7:** Finalizar proyectos |
| **CDU.ID.01** | **Proponer datos y metadatos**            | Son RF en los que se sugieren nuevos datos y metadatos para el mapa de datos. | - **RFC8:** Proponer datos para el mapa<br/>- **RFC9:** Proponer metadatos |
| **CDU.ID.02** | **Obtener información para análisis**     | Son RF que tienen en común que están enfocados a obtener información para hacer un análisis, uno mediante la consulta de repositorios y otro mediante la solicitud de informes de calidad. | - **RFC10:** Descubrir datos en los repositorios<br/>- **RFC11:** Solicitar informes de calidad de datos |
| **CDU.GS.01** | **Gestionar permisos de acceso**          | Definir los permisos de acceso a datos y metadatos.          | - **RFC12:** Administrar permisos de acceso                  |
| **CDU.GC.01** | **Evaluar y generar informes de calidad** | Son RF que brindan las herramientas de trabajo a los gestores de calidad para generar los informes de calidad que solicitan los implicados en los datos. De esta manera, se puede medir y evaluar la calidad para generar informes de calidad. | - **RFC13:** Realizar mediciones de calidad<br/>- **RFC14:** Realizar evaluaciones de calidad<br/>- **RFC15:** Generar informes de calidad |
| **CDU.UM.01** | **Acceder a los metadatos**               | Permitir a los usuarios (UM) consultar los metadatos y la información sobre la trazabilidad de los datos. | - **RFC16:** Acceder a los metadatos                         |

### Servidor

| **ID**       | **Nombre**                                            | **Descripción**                                              | Requisitos Funcionales                                       |
| ------------ | ----------------------------------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| **CDU.S.01** | **Procesar y almacenar proyectos**                    | Son RF que tienen en común el procesado, registro y almacenamiento de los distintos parámetros de los proyectos en el servidor. | - **RFS1:** Procesar configuración de proyectos<br/>- **RFS2:** Gestionar permisos de colaboradores<br/>- **RFS3:** Validar clasificación de datos<br/>- **RFS4:** Conectar a orígenes de datos |
| **CDU.S.02** | **Procesar estado de trabajos y tareas**              | Procesar el estado de los trabajos (confirmación o rechazo de propuestas) y tareas asignadas por el PD (propietario de datos) a los distintos colaboradores, así como actualizar el estado el proyecto en el servidor. | - **RFS5:** Confirmar aprobación o rechazo<br/>**RFS6:** Enviar y actualizar tareas<br/>- **RFS7:** Confirmar cierre de proyectos |
| **CDU.S.03** | **Validar y registrar datos y metadatos**             | Validar y resgistrar los datos y metadatos propuestos por el ID (implicado en los datos) en el servidor. | - **RFS8:** Validar y registrar datos propuestos<br/>- **RFS9:** Registrar metadatos propuestos |
| **CDU.S.04** | **Procesar y proporcionar información para análisis** | Procesa la información dada por el ID (implicado en los datos) para proporcionarle información que le servirá para analizar nuevos repositorios o bien guardará la solicitud de informes de calidad. | - **RFS10:** Procesar descubrimiento de datos en los repositorios<br/>- **RFS11:** Procesar solicitud de informe de calidad |
| **CDU.S.05** | **Controlar el acceso**                               | Validar y aplicar los permisos de acceso establecidos por el GS (gestor de seguridad) al servidor para evitar o permitir el acceso dependiendo de quién se trate. | - **RF12:** Controlar y aplicar permisos de acceso           |
| **CDU.S.06** | **Generar mediciones de calidad**                     | Procesar las evaluaciones y mediciones de calidad realizadas por los gestores de calidad en el servidor, así como los informes de calidad resultantes, que serán entregados a los interesados en los datos. | - **RFS13:** Procesar mediciones de calidad<br/>- **RFS14:** Procesar evaluación de calidad<br/>- **RFS15:** Almacenar informes de calidad |
| **CDU.S.07** | **Proveer acceso a los metadatos**                    | Proveer acceso a los usuarios (UM) a los metadatos guardados en el servidor, así como registrar y mantener actualizada la trazabilidad de los datos. | - **RFS16:** Proveer acceso a los metadatos                  |



## 8. Diagramas de casos de uso

Para representar gráficamente los casos de uso encontrados, utilizamos la herramienta Visual Paradigm para confeccionar los siguientes diagramas de casos de uso:

### Propietario de los Datos (PD)

![image](https://github.com/user-attachments/assets/c56c0d2c-d620-4e8c-b99f-065ec23d30bc)

### Implicados en los Datos (ID)

![image](https://github.com/user-attachments/assets/8db54495-5ecc-4521-b832-0319924984dd)

### Gestores de Seguridad (GS)

![image](https://github.com/user-attachments/assets/4a0ee03e-aedd-465c-b706-8ef21ae1d6fe)

### Gestores de Calidad de datos (GC)

![image](https://github.com/user-attachments/assets/c816bf0d-0045-43b4-a6a4-e352231f305e)

### Usuarios de Metadatos (UM)

![image](https://github.com/user-attachments/assets/3561b932-f11f-41f4-b13b-11af215b9577)

### Servidor (S)

![image](https://github.com/user-attachments/assets/c57213f2-4cb6-49e0-a672-5a82b683022e)

## 9. Grupos funcionales

Para trabajar de forma más eficiente y rápida, utilizaremos la técnica de los grupos funcionales, que consiste en unir los CDU del cliente y del servidor que se corresponden entre sí. Cada uno de los grupos funcionales, se desarrollarán en una iteración distinta. De esta forma, obtenemos los siguientes:

| Grupo Funcional | Iteración | Casos de uso                      | Nombre                                                       |
| --------------- | --------- | --------------------------------- | ------------------------------------------------------------ |
| **G1**          | it1       | CDU.PD.01<br />----<br />CDU.S.01 | Configurar y organizar proyectos<br />----<br />Procesar y almacenar proyectos |
| **G2**          | it2       | CDU.PD.02<br />----<br />CDU.S.02 | Control de trabajo y tareas<br />----<br />Procesar estado de trabajos y tareas |
| **G3**          | it3       | CDU.ID.01<br />----<br />CDU.S.03 | Proponer datos y metadatos<br />----<br />Validar y registrar datos y metadatos |
| **G4**          | it4       | CDU.ID.02<br />----<br />CDU.S.04 | Obtener información para análisis<br />----<br />Procesar y proporcionar información para análisis |
| **G5**          | it5       | CDU.GS.01<br />----<br />CDU.S.05 | Gestionar permisos de acceso<br />----<br />Controlar el acceso |
| **G6**          | it6       | CDU.GC.01<br />----<br />CDU.S.06 | Evaluar y generar de informes de calidad<br />----<br />Generar mediciones de calidad |
| **G7**          | it7       | CDU.UM.01<br />----<br />CDU.S.07 | Acceder a los metadatos<br />----<br />Proveer acceso a los metadatos |



## 10. Asignación de prioridades

Establecemos 3 niveles de prioridad según la importancia que tiene llevar a cabo cada caso de uso:

- **Prioridad 1:** Aquellos CDU que resultan fundamentales para la arquitectura del sistema.
- **Prioridad 2:** Casos de uso que son importantes, pero dependen de los casos de uso de prioridad 1.
- **Prioridad 3:** Casos de uso más específicos y menos críticos para el sistema.

| Grupo Funcional | Prioridad |
| --------------- | --------- |
| **G1**          | 1         |
| **G2**          | 1         |
| **G3**          | 2         |
| **G4**          | 2         |
| **G5**          | 1         |
| **G6**          | 3         |
| **G7**          | 3         |



## 11. Estimación de trabajo

### Días por iteración

Para poder planificar adecuadamente los tiempo empleados en cada iteración, establecemos que para poder acabar el proyecto en la fecha límite establecida, el 16/12/2024, se deben destinar en cada iteración los siguientes días:

| Iteración | Días destinados |
| --------- | --------------- |
| it0       | 5 días          |
| it1       | 5 días          |
| it2       | 5 días          |
| it3       | 5 días          |
| it4       | 5 días          |
| it5       | 5 días          |
| it6       | 4 días          |
| it7       | 4 días          |
| itf       | 15 días         |



### Calendario

Empezando el 1 de octubre y respetando los días festivos, obtenemos la siguiente configuración de días sobre un calendario: 

| ![image](https://github.com/user-attachments/assets/fdaf1bc0-2fb3-47ad-a83d-811e4deb54af) | ![image](https://github.com/user-attachments/assets/bddf45dd-20cf-4490-95fb-ca751d7f3e13) |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| ![image](https://github.com/user-attachments/assets/17ae5038-01d6-450e-aedb-54fd506c560b) |                                                              |

Donde los días marcados con un asterisco representan los días en los que se celebraran reuniones de control.



###  Tabla RADIP

Para trabajar en este proyecto utilizaremos el Proceso Unificado de Desarrollo (PUD). Las cuatro fases que tiene, inicio, elaboración, construcción y transición, se destinarán respectivamente a trabajar las siguientes iteraciones:

| FASES PUD       | INICIO                         | ELABORACIÓN   | CONSTRUCCIÓN | TRANSICIÓN    |
| --------------- | ------------------------------ | ------------- | ------------ | ------------- |
| **Iteraciones** | It0                            | It1 - It5     | It6 - It7    | Itf           |
| **Resultado**   | Planificación (este documento) | Versión Alpha | Versión Beta | Versión Final |

Haciendo ahora el reparto de horas según las fases RADIP, lo repartimos de la siguiente manera por cliente y servidor:

![image](https://github.com/user-attachments/assets/0f4a8319-cb4e-4dca-ab32-5fc6ca99fe2a)

![image](https://github.com/user-attachments/assets/d2234ce0-2989-4793-b0a2-34af233dd165)

Que al utilizar grupos funcionales resulta así:

![image](https://github.com/user-attachments/assets/b02a7662-1438-4510-8674-b23438e980e5)

Y teniendo en cuenta que dependiendo de la función que desempeñen los recursos de este equipo se cobra un precio distinto:

![image](https://github.com/user-attachments/assets/7c2acbcc-bb6c-4a76-83eb-be4057a69c6c)

Obtenemos finalmente la tabla RADIP:

![image](https://github.com/user-attachments/assets/13b53a0c-58f0-4a3b-bf99-2acc8e01e707)

Donde efectivamente se refleja, gracias a la utilización de fórmulas específicas en excel, que el cálculo está bien hecho al terminar en la fecha indicada, el 16/12/2024. Obtenemos los siguientes parámetros:

- **Horas totales:** 424 horas
- **Días totales:** 53 días
- **Coste total:** **33140 €**