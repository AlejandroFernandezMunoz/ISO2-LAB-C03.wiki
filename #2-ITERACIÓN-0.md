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

| F       | **Nombre**                          | **Descripción**                                              |
| ------- | ----------------------------------- | ------------------------------------------------------------ |
| **F1**  | **Mapa de Activos de Datos**        | Crear un mapa que muestre dónde se almacenan los datos y cómo están conectados los repositorios. |
| **F2**  | **Procesos de Negocio**             | Documentar en qué procesos se usan los datos y cómo afectan a las operaciones. |
| **F3**  | **Requisitos de Datos**             | Identificar los datos necesarios para cada proceso de negocio y describirlos junto a sus fuentes. |
| **F4**  | **Asignación de Responsabilidades** | Especificar quiénes son los responsables de gestionar y usar los datos en los proyectos. |
| **F5**  | **Clasificación de Datos**          | Clasificar los datos en categorías como confidenciales o no confidenciales. |
| **F6**  | **Dominios de Datos**               | Agrupar los datos en grandes áreas como RRHH o Contabilidad. |
| **F7**  | **Permisos de Acceso**              | Gestionar quién puede acceder a los datos, facilitando la comunicación entre propietarios y usuarios. |
| **F8**  | **Creación de Metadatos**           | Generar metadatos de negocio, técnicos y operativos para documentar los datos. |
| **F9**  | **Solicitudes y Alertas**           | Implementar un sistema de solicitudes y alertas para gestionar el acceso a los datos. |
| **F10** | **Conexiones a Repositorios**       | Gestionar las conexiones a bases de datos mediante conectores como JDBC u ODBC. |
| **F11** | **Descripción de Datos**            | Documentar los datos en niveles conceptual, lógico y físico. |
| **F12** | **Ciclo de Vida del Dato y Linaje** | Describir el ciclo de vida del dato, rastreando su creación y flujo en los sistemas. |



## 4. Tipos de Usuario

| U      | Nombre                           | Descripción                                                  |
| ------ | -------------------------------- | ------------------------------------------------------------ |
| **U1** | **Propietario de los Datos**     | Son responsables de que los datos estén siempre actualizados, deciden qué se aprueba y qué no, y gestionan los proyectos. |
| **U2** | **Implicados en los Datos**      | Colaboran en los proyectos de datos, proponiendo datos y metadatos, y ayudan en el proceso de aprobación. |
| **U3** | **Gestores de Seguridad**        | Controlan quién puede acceder a los datos y metadatos, siguiendo las políticas de seguridad de la organización. |
| **U4** | **Gestores de Calidad de Datos** | Se encargan de medir y evaluar la calidad de los datos y generar informes sobre estos. |
| **U5** | **Usuarios de Metadatos**        | Pueden ver y usar los metadatos permitidos para hacer su trabajo, como desarrollar aplicaciones o realizar análisis. |

Y por tipo de usuario, se encuentran una serie de requisitos funcionales, que se describen a continuación:



## 5. Requisitos Funcionales (RF)

Se muestran los requisitos funcionales dependiendo del usuario:

### U1 - Propietario de los Datos

| RF      | **Nombre**                               | **Descripción**                                              |
| ------- | ---------------------------------------- | ------------------------------------------------------------ |
| **RF1** | **Configurar proyectos**                 | Pueden crear proyectos para organizar los datos de la empresa. |
| **RF2** | **Incorporar colaboradores**             | Pueden añadir personas a los proyectos, definiendo quién puede participar y qué nivel de acceso tienen. |
| **RF3** | **Clasificar y categorizar datos**       | Son responsables de organizar los datos en categorías (por ejemplo, confidencial o público). |
| **RF4** | **Seleccionar orígenes de datos**        | Deciden de dónde provienen los datos para los proyectos.     |
| **RF5** | **Aprobar o rechazar flujos de trabajo** | Revisan las propuestas de otros colaboradores y deciden si se aceptan o no. |
| **RF6** | **Asignar tareas**                       | Pueden asignar tareas a otros participantes a través de un sistema de tickets. |
| **RF7** | **Finalizar proyectos**                  | Dar por terminado un proyecto cuando todas las tareas se han completado. |



### U2 - Implicados en los Datos

| RF       | **Nombre**                                 | **Descripción**                                              |
| -------- | ------------------------------------------ | ------------------------------------------------------------ |
| **RF8**  | **Proponer datos para el mapa de datos**   | Pueden sugerir qué datos se deben agregar al mapa de datos de la empresa. |
| **RF9**  | **Proponer metadatos**                     | Pueden proponer descripciones (metadatos) para los datos, ayudando a organizarlos mejor. |
| **RF10** | **Descubrir datos en los repositorios**    | Tienen la capacidad de explorar los repositorios de la empresa para encontrar nuevos datos útiles. |
| **RF11** | **Solicitar informes de calidad de datos** | Pueden pedir informes para evaluar la calidad de los datos disponibles. |



### U3 - Gestores de Seguridad

| RF       | **Nombre**                         | **Descripción**                                              |
| -------- | ---------------------------------- | ------------------------------------------------------------ |
| **RF12** | **Administrar permisos de acceso** | Se encargan de definir qué usuarios pueden acceder a qué datos y metadatos, siguiendo las políticas de seguridad. |



### U4 - Gestores de Calidad de Datos

| RF       | **Nombre**                                  | **Descripción**                                              |
| -------- | ------------------------------------------- | ------------------------------------------------------------ |
| **RF13** | **Realizar mediciones de calidad de datos** | Ejecutan evaluaciones para medir qué tan buenos o útiles son los datos. |
| **RF14** | **Realizar evaluaciones de calidad**        | Revisan los datos para comprobar si cumplen con los estándares de calidad establecidos. |
| **RF15** | **Generar informes de calidad de datos**    | Crean reportes que muestran los resultados de las evaluaciones de calidad de los datos. |



### U5 -Usuarios de Metadatos

| RF       | **Nombre**                  | **Descripción**                                              |
| -------- | --------------------------- | ------------------------------------------------------------ |
| **RF16** | **Acceder a los metadatos** | Pueden consultar y utilizar los metadatos disponibles para su trabajo, siguiendo las restricciones de seguridad. |



## 6. Requisitos no Funcionales (RNF)

| RNF      | Nombre                             | Descripción                                                  |
| -------- | ---------------------------------- | ------------------------------------------------------------ |
| **RNF1** | **Multidispositivo**               | Se debe poder usar la aplicación en diferentes dispositivos (móvil, escritorio, web). |
| **RNF2** | **Arquitectura Cliente/Servidor**  | Se debe seguir un formato cliente/servidor para soportar múltiples usuarios y dispositivos. |
| **RNF3** | **Mantenibilidad y Escalabilidad** | Debe ser fácil de mantener y de escalar para futuros clientes y usos. |



## 7. Casos de Uso (CDU)

Transformando los requisitos funcionales extraídos, determinamos los siguientes casos de uso:

### CDU1: Configurar y gestionar proyectos de datos

En este caso de uso, agrupamos la funcionalidad de los requisitos RF1, RF2, RF4, RF6 y RF7, puesto que todos ellos están relacionados con la creación y gestión de proyectos, desde su configuración inicial hasta su finalización. 

- **Usuario:** Propietario de los Datos (U1)

- **Requisitos Funcionales implicados:**

  | RF      | **Nombre**                     |
  | ------- | ------------------------------ |
  | **RF1** | Configurar proyectos           |
  | **RF2** | Incorporar colaboradores       |
  | **RF4** | Seleccionar orígenes de datos  |
  | **RF6** | Asignar tareas a participantes |
  | **RF7** | Finalizar proyectos            |

- **Descripción:**
  El propietario de los datos puede crear y gestionar proyectos de datos, y eso incluye configurar nuevos proyectos, seleccionar colaboradores, definir los orígenes de datos, asignar tareas a los participantes y finalizar proyectos cuando se completen todas las tareas.

  

### CDU2: Clasificar y organizar datos

Este caso de uso se destina a la funcionalidad del requisito RF3, ya que clasificar y organizar los datos es una acción específica que se realiza dentro de la gestión de proyectos.

- **Usuario:** Propietario de los Datos (U1)

- **Requisito Funcional implicado:**

  | RF      | **Nombre**                     |
  | ------- | ------------------------------ |
  | **RF3** | Clasificar y categorizar datos |

- **Descripción:** 
  El propietario de los datos organiza y clasifica los datos dentro de un proyecto en categorías como confidenciales o no confidenciales.



### CDU3: Aprobar o rechazar flujos de trabajo

Este caso de uso se destina a la funcionalidad del requisito RF5, ya que la aprobación de flujos es una tarea independiente dentro del ciclo de vida del proyecto y tiene su propio proceso de decisión.

- **Usuario:** Propietario de los Datos (U1)

- **Requisito Funcional implicado:**

  | RF      | **Nombre**                           |
  | ------- | ------------------------------------ |
  | **RF5** | Aprobar o rechazar flujos de trabajo |

- **Descripción:** 
  El propietario de los datos puede revisar y aprobar o rechazar las propuestas de otros colaboradores.



### CDU4: Proponer y gestionar datos para el mapa

En este caso de uso, agrupamos la funcionalidad de los requisitos RF8 y RF9, puesto que proponer datos y metadatos son actividades relacionadas con la incorporación de información al mapa de datos.

- **Usuario:** Implicados en los Datos (U2)

- **Requisitos Funcionales implicados:**

  | RF      | **Nombre**                           |
  | ------- | ------------------------------------ |
  | **RF8** | Proponer datos para el mapa de datos |
  | **RF9** | Proponer metadatos                   |

- **Descripción:**
  Los implicados en los datos pueden sugerir qué datos y metadatos se deben añadir al mapa de datos.



### CDU5: Explorar y descubrir datos en repositorios

Este caso de uso se destina a la funcionalidad del requisito RF10, ya que la exploración de datos en los repositorios es un proceso autónomo relacionado con la búsqueda y descubrimiento de datos.

- **Usuario:** Implicados en los Datos (U2)

- **Requisito Funcional implicado:**

  | RF       | **Nombre**                          |
  | -------- | ----------------------------------- |
  | **RF10** | Descubrir datos en los repositorios |

- **Descripción:** 
  Los implicados en los datos pueden buscar nuevos útiles en los repositorios de la empresa.



### CDU6: Solicitar y generar informes de calidad de datos

En este caso de uso, agrupamos la funcionalidad de los requisitos RF11 y RF15, puesto que ambos están centrados en la evaluación y generación de informes de calidad, creando un flujo natural.

- **Usuarios:** Implicados en los Datos (U2), Gestores de Calidad de Datos (U4)

- **Requisitos Funcionales implicados:**

  | RF       | **Nombre**                             |
  | -------- | -------------------------------------- |
  | **RF11** | Solicitar informes de calidad de datos |
  | **RF15** | Generar informes de calidad de datos   |

- **Descripción:** 
  Los implicados en los datos pueden solicitar informes de calidad que generan los gestores de calidad de datos.



### CDU7: Administrar permisos de acceso

Este caso de uso se destina a la funcionalidad del requisito RF12, ya que gestionar los permisos de acceso es una actividad específica de seguridad y control de usuarios.

- **Usuario:** Gestores de Seguridad (U3)

- **Requisito Funcional implicado:**

  | RF       | **Nombre**                     |
  | -------- | ------------------------------ |
  | **RF12** | Administrar permisos de acceso |

- **Descripción:** 
  Los gestores de seguridad gestionan los permisos de acceso a los datos y metadatos, definiendo quién puede ver o modificar cada tipo de dato.

### CDU8: Realizar evaluaciones y mediciones de calidad

En este caso de uso, agrupamos la funcionalidad de los requisitos RF13 y RF14, puesto que ambos están relacionados con medir la calidad de los datos.

- **Usuarios:** Gestores de Calidad de Datos (U4)

- **Requisitos Funcionales implicados:**

  | RF       | **Nombre**                              |
  | -------- | --------------------------------------- |
  | **RF13** | Realizar mediciones de calidad de datos |
  | **RF14** | Realizar evaluaciones de calidad        |

- **Descripción:** Los gestores de calidad miden y evalúan la calidad de los datos para asegurar que cumplen con los estándares de la organización.



### CDU9: Consultar y usar metadatos

Este caso de uso se destina a la funcionalidad del requisito RF16, ya que consultar metadatos es una acción sencilla que cubre una tarea específica.

- **Usuario:** Usuarios de Metadatos (U5)

- **Requisito Funcional implicado:**

  | RF       | **Nombre**              |
  | -------- | ----------------------- |
  | **RF16** | Acceder a los metadatos |

- **Descripción:** 
  Los usuarios de metadatos pueden consultar los metadatos disponibles para su trabajo, respetando las restricciones de acceso.


### Diagrama de casos de uso

Llevamos a cabo un diagrama de los casos de uso extraídos mediante la herramienta Visual Paradigm para visualizar gráficamente las relaciones entre los CDU y los distintos tipos de usuario: [Descargar PDF](https://github.com/user-attachments/files/17479617/Diagrama.de.Casos.de.Uso.22_10.pdf)

![CDUISOII](https://github.com/user-attachments/assets/84b12c90-008d-44ec-9101-81b77ebc929e)

## 8. Detalles del proyecto

### Metodología de desarrollo

El proyecto se desarrollará mediante la metodología de desarrollo conocida como Proceso Unificado de Desarrollo (PUD). Por tanto, todo el trabajo que rodea este proyecto se dividirá en 4 fases globales:

- **Inicio - Iteración Inicial**
- **Elaboración**
- **Construcción**
- **Transición - Iteración Final**

Las horas trabajadas durante este proyecto en las fases de Elaboración y Construcción dependerán de la distribución de horas que indicaremos posteriormente. Las horas trabajadas en las fases de Inicio y Transición están fijados de antemano con el siguiente precio y duración: 

| Iteración         | Duración              | Tiempo |
| ----------------- | --------------------- | ------ |
| Iteración Inicial | 1 semana (40 horas)   | 1000 € |
| Iteración Final   | 3 semanas (120 horas) | 2000 € |

Este proyecto avanzará de forma iterativa-incremental, es decir, mediante un número determinado de iteracciones que corresponde al número de casos de uso que se hayan encontrado.

En cada iteración, para poder dar lugar a la correcta ejecución de un caso de uso, el caso de uso pasará por las fases RADIP, es decir:

- **Requisitos**

- **Análisis**

- **Desarrollo**

- **Implementación**

- **Pruebas**

  

### Equipo

El equipo está compuesto por los siguientes recursos, con distintas especialidades, que cobra un precio distinto dependiendo de su especialidad:

![image-20241016230146607](https://github.com/user-attachments/assets/afcba5bc-ae7a-4886-9d3f-64e00e50c6ba)


### Estimación de trabajo

Para determinar un presupuesto final, primero debemos clasificar los casos de uso que se van a desarrollar por prioridades:

#### Asignación de prioridades

Establecemos 3 niveles de prioridad según la importancia que tiene llevar a cabo cada caso de uso:

- **Prioridad 1:** Aquellos CDU que resultan fundamentales para la arquitectura del sistema, son:

  | CDU  | Nombre                                           |
  | ---- | ------------------------------------------------ |
  | CDU1 | Configurar y Gestionar Proyectos de Datos        |
  | CDU4 | Proponer y Gestionar Datos para el Mapa          |
  | CDU6 | Solicitar y Generar Informes de Calidad de Datos |

  

- **Prioridad 2:** Casos de uso que son importantes, pero dependen de los casos de uso de prioridad 1, son:

  | CDU  | Nombre                                     |
  | ---- | ------------------------------------------ |
  | CDU2 | Clasificar y Organizar Datos               |
  | CDU5 | Explorar y Descubrir Datos en Repositorios |
  | CDU7 | Administrar Permisos de Acceso             |



- **Prioridad 3:** Casos de uso más específicos y menos críticos para el sistema, son:

  | CDU  | Nombre                                        |
  | ---- | --------------------------------------------- |
  | CDU3 | Aprobar o Rechazar Flujos de Trabajo          |
  | CDU8 | Realizar Evaluaciones y Mediciones de Calidad |
  | CDU9 | Consultar y Usar Metadatos                    |



#### Asignación de horas

Para asignar las horas que de forma específica dedicamos a cada fase de cada iteración, hacemos una estimación fijándonos en la prioridad y la complejidad de cada caso de uso. 

Los CDU más importantes, de prioridad 1, tienen una mayor cantidad de horas otorgadas en las fases RAPID, sobre todo en implementación, dado que son fundamentales para el sistema, y requiere un trabajo exhaustivo. 

También nos fijamos en su complejidad técnica. Al utilizarse una arquitectura cliente-servidor, el servidor requiere más tiempo en diseño e implementación que el cliente.



#### Tablas de Horas

Por tanto, obtenemos estas tablas:

![image](https://github.com/user-attachments/assets/502ea88e-71a2-4683-b919-4c5a3400e982)

![image](https://github.com/user-attachments/assets/be46c449-298d-44d8-b309-a27c7d498df0)

Para trabajar de forma más eficiente y rápida, utilizaremos la técnica de los grupos funcionales, que consiste en unir los CDU del cliente y del servidor que se corresponden entre sí sumando ambas cargas de trabajo en cada fase:

![image](https://github.com/user-attachments/assets/7f031d1f-640d-46ea-8969-9fd8fe2b991a)

Esta última será la que utilicemos para determinar de forma precisa a continuación el presupuesto final del proyecto.

## 9. Presupuesto del proyecto

Haciendo los cálculos en la [tabla](https://pruebasaluuclm-my.sharepoint.com/:x:/g/personal/alejandro_fdez3_alu_uclm_es/ES-ZhgLuq0BLrI3MF1Wi33kBgojH0JsBeHnxK0OSDoZCZg?e=0LJ14q):

![image](https://github.com/user-attachments/assets/ad207f22-eda0-4143-9968-50966e6f6e9e)

Obtenemos que el presupuesto final del proyecto rondará aproximadamente 49870€, que eventualmente sería terminado el 29/01.

## 10. Calendario

Para tener una visión más clara de como se distribuyen los fines de semana y festivos en el desarrollo de cada una de las fases del proyecto, desarrollamos el siguiente calendario:

![image-20241022194009383](https://github.com/user-attachments/assets/c83101ea-f250-4a6b-bcdc-80ef3ea0783b)

