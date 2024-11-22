# Gestión de la configuración

## Organización

El desarrollo de este proyecto está dividido en 7 iteraciones, que ajustadas en el Proceso Unificado de Desarrollo (PUD) se disponen así:

| FASES PUD       | INICIO                         | ELABORACIÓN   | CONSTRUCCIÓN | TRANSICIÓN    |
| --------------- | ------------------------------ | ------------- | ------------ | ------------- |
| **Iteraciones** | It0                            | It1 - It5     | It6 - It7    | Itf           |
| **Resultado**   | Planificación (este documento) | Versión Alpha | Versión Beta | Versión Final |

**En cada iteración, el coordinador creará una serie de tareas específicas en forma de issues, que se asignarán entre los distintos miembros del grupo.**



## Componentes y Funcionalidades

El trabajo está dividido en diferentes componentes, que representan los tipos de usuarios que interactúan con el sistema, incluyendo el servidor, de la siguiente manera:

- **Componente 1:** Propietarios de los Datos (PD)
- **Componente 2:** Implicados en los Datos (ID)
- **Componente 3:** Gestores de Seguridad (GS)
- **Componente 4:** Gestores de Calidad (GC)
- **Componente 5:** Usuarios de Metadatos (UM)
- **Componente 6:** Servidor (S)

En la iteración 0, nos hemos encargado de mapear los requisitos funcionales en casos de uso y agrupar estos en grupos funcionales junto con el servidor. Cada componente representará un conjunto de casos de uso. Y cada caso de uso, representará un conjunto de funcionalidades. De esta manera, en cada una de las iteracciones, y siguiendo el orden de prioridad establecido, se deberán hacer los siguientes componentes:

**Iteración 1**

- **Componente 1**

| Iteración | **Caso de Uso** | **Descripción**                  | Funcionalidades                                            |
| --------- | --------------- | -------------------------------- | ---------------------------------------------------------- |
| **it1**   | **CDU.PD.01**   | Configurar y organizar proyectos | - **RFC1**<br />- **RFC2**<br />- **RFC3**<br />- **RFC4** |

- **Componente 6**

| Iteración | **Caso de Uso** | **Descripción**                | Requisitos                                                 |
| --------- | --------------- | ------------------------------ | ---------------------------------------------------------- |
| **it1**   | **CDU.S.01**    | Procesar y almacenar proyectos | - **RFS1**<br />- **RFS2**<br />- **RFS3**<br />- **RFS4** |



**Iteración 2**

- **Componente 1**

| **Iteración** | **Caso de Uso** | **Descripción**             | Funcionalidades                            |
| ------------- | --------------- | --------------------------- | ------------------------------------------ |
| **it2**       | **CDU.PD.02**   | Control de trabajo y tareas | - **RFC5**<br />- **RFC6**<br />- **RFC7** |

- **Componente 6**

| Iteración | **Caso de Uso** | **Descripción**                      | Funcionalidades                            |
| --------- | --------------- | ------------------------------------ | ------------------------------------------ |
| **it2**   | **CDU.S.02**    | Procesar estado de trabajos y tareas | - **RFS5**<br />- **RFS6**<br />- **RFS7** |



**Iteración 3**

- **Componente 3**

| **Iteración** | **Caso de Uso** | **Descripción**              | Funcionalidades |
| ------------- | --------------- | ---------------------------- | --------------- |
| **it3**       | **CDU.GS.01**   | Gestionar permisos de acceso | - **RFC12**     |

- **Componente 6**

| **Iteración** | **Caso de Uso** | **Descripción**     | Funcionalidades |
| ------------- | --------------- | ------------------- | --------------- |
| **it3**       | **CDU.S.05**    | Controlar el acceso | - **RFS12**     |



**Iteración 4**

- **Componente 2**

| **Iteración** | **Caso de Uso** | **Descripción**            | Funcionalidades            |
| ------------- | --------------- | -------------------------- | -------------------------- |
| **it4**       | **CDU.ID.01**   | Proponer datos y metadatos | - **RFC8**<br />- **RFC9** |

- **Componente 6**

| **Iteración** | **Caso de Uso** | **Descripción**                       | Funcionalidades            |
| ------------- | --------------- | ------------------------------------- | -------------------------- |
| **it4**       | **CDU.S.03**    | Validar y registrar datos y metadatos | - **RFS8**<br />- **RFS9** |



**Iteración 5**

- **Componente 2**

| **Iteración** | **Caso de Uso** | **Descripción**                   | Funcionalidades              |
| ------------- | --------------- | --------------------------------- | ---------------------------- |
| **it5**       | **CDU.ID.02**   | Obtener información para análisis | - **RFC10**<br />- **RFC11** |

- **Componente 6**

| **Iteración** | **Caso de Uso** | **Descripción**                     | Funcionalidades              |
| ------------- | --------------- | ----------------------------------- | ---------------------------- |
| **it5**       | **CDU.S.04**    | Procesar y proporcionar información | - **RFS10**<br />- **RFS11** |



**Iteración 6**

- **Componente 4**

| **Iteración** | **Caso de Uso** | **Descripción**                       | Funcionalidades                               |
| ------------- | --------------- | ------------------------------------- | --------------------------------------------- |
| **it6**       | **CDU.GC.01**   | Evaluar y generar informes de calidad | - **RFC13**<br />- **RFC14**<br />- **RFC15** |

- **Componente 6**

| **Iteración** | **Caso de Uso** | **Descripción**               | Funcionalidades                               |
| ------------- | --------------- | ----------------------------- | --------------------------------------------- |
| **it6**       | **CDU.S.06**    | Generar mediciones de calidad | - **RFS13**<br />- **RFS14**<br />- **RFS15** |



**Iteración 7**

- **Componente 5**

| **Iteración** | **Caso de Uso** | **Descripción**         | Funcionalidades |
| ------------- | --------------- | ----------------------- | --------------- |
| **it7**       | **CDU.UM.01**   | Acceder a los metadatos | - **RFC16**     |

- **Componente 6**

| **Iteración** | **Caso de Uso** | **Descripción**                | Funcionalidades |
| ------------- | --------------- | ------------------------------ | --------------- |
| **it7**       | **CDU.S.07**    | Proveer acceso a los metadatos | - **RFS16**     |



## Flujo de trabajo

### Finalización de tareas

Cuando uno de los miembros del grupo termina una de las tareas asignadas, para dejarlo reflejado bastará con cerrar el issue.

### Adición de cambios en tareas

Los cambios que se lleven a cabo durante el trabajo en alguna de las tareas se deberán subir progresivamente mediante commits, para de esta manera guardar el trabajo en GitHub. Estos commits deberán realizarse en las fechas planificadas para así seguir los tiempos marcados por la planificación de la iteración 0, a no ser que al cerrar la tarea se le indique lo contrario.

### Interacción con ramas

Siguiendo la organización de funcionalidades por iteración, se establece:

- Para cada una de las funcionalidades que se han de hacer, se debe crear una rama `feature` de trabajo, que es solapable. Así cada uno de los miembros del equipo, o varios, pueden trabajar sobre una funcionalidad específica.
- Cuando uno de los miembros del equipo haya terminado su trabajo en una funcionalidad específica y quiera integrarlo con el código general del proyecto (rama `develop`), creará una pull request, que deberá ser aprobada por el coordinador.
- Al terminar las funcionalidades, se fusionará con la rama `develop` el contenido de la rama `feature` que se tenga de esa funcionalidad.
- Cuando llegue el momento de lanzar las versiones preliminares, se fusionará el contenido de la rama `develop` con el contenido de la rama `release`. Eso será cuando se saquen las versiones alpha, beta y final, que son respectivamente en las iteraciones 5, 7 y final.



## Gestión de Versiones

### Commits

Para mantener un control claro de los cambios en el código y documentos, se establece una nomenclatura estándar para los nombres de los commits. 

De esta manera, se seguirá la siguiente estructura: `"<Fase RADIP> <Usuario> v.X.Y.Z"`

- **Fase RADIP:** Requisitos, Análisis, Desarrollo, Implementación o Pruebas.
- **Usuario:** 

  - Propietario de los Datos (**PD**)
  - Implicados en Datos (**ID**)
  - Gestores de Seguridad (**GS**)
  - Gestores de Calidad (**GC**)
  - Usuarios de Metadatos (**UM**)
  - Servidor (**S**)
- **Versión (X.Y.Z):** Indica la versión de la fase RADIP en el commit. La estructura de versiones sigue el Semantic Versioning de la siguiente forma:

  - **X - Major:** Cambios importantes que pueden romper la compatibilidad.
  - **Y - Minor:** Funcionalidades añadidas o actualizaciones.
  - **Z - Patch:** Correcciones de errores o ajustes menores.

**Ejemplos de commits:**

- `"Implementacion PD v.0.1.0"`

- `"Análisis GS v.0.2.1"`

- `"Pruebas UM v.0.3.0"`  

  

### Versiones del sistema

En el caso de las versiones del sistema, se aplica de nuevo el Semantic Versioning. En las tablas siguientes, se añaden los campos ***Versión componente*** y ***Versión sistema***, que se refieren a:

- ***Versión componente:*** Es la versión resultante de implementar todas las funcionalidades del componente específico. 
- ***Versión sistema:*** Es la versión que representa la adición de este componente en el sistema global.

#### Componente 1: PD

| Versión componente | Versión sistema | **Iteración** | **Caso de Uso** | **Descripción**                  | Funcionalidades        |
| ------------------ | --------------- | ------------- | --------------- | -------------------------------- | ---------------------- |
| ***v.0.1.0***      | ***v.0.1.0***   | it1           | CDU.PD.01       | Configurar y organizar proyectos | RFC1, RFC2, RFC3, RFC4 |
| ***v.0.2.0***      | ***v.0.2.0***   | it2           | CDU.PD.02       | Control de trabajo y tareas      | RFC5, RFC6, RFC7       |

#### Componente 2: ID

| Versión componente | Versión sistema | **Iteración** | **Caso de Uso** | **Descripción del Caso de Uso**   | Funcionalidades |
| ------------------ | --------------- | ------------- | --------------- | --------------------------------- | --------------- |
| ***v.0.1.0***      | ***v.0.4.0***   | it4           | CDU.ID.01       | Proponer datos y metadatos        | RFC8, RFC9      |
| ***v.0.2.0***      | ***v.0.5.0***   | it5           | CDU.ID.02       | Obtener información para análisis | RFC10, RFC11    |



#### Componente 3: GS

| Versión componente | Versión sistema | **Iteración** | **Caso de Uso** | **Descripción del Caso de Uso** | Funcionalidades |
| ------------------ | --------------- | ------------- | --------------- | ------------------------------- | --------------- |
| ***v.0.1.0***      | ***v.0.3.0***   | it3           | CDU.GS.01       | Gestionar permisos de acceso    | RFC12           |



#### Componente 4: GC

| Versión componente | Versión sistema | **Iteración** | **Caso de Uso** | **Descripción del Caso de Uso**       | Funcionalidades     |
| ------------------ | --------------- | ------------- | --------------- | ------------------------------------- | ------------------- |
| ***v.0.1.0***      | ***v.0.6.0***   | it6           | CDU.GC.01       | Evaluar y generar informes de calidad | RFC13, RFC14, RFC15 |



#### Componente 5: UM

| Versión componente | Versión sistema | **Iteración** | **Caso de Uso** | **Descripción del Caso de Uso** | Funcionalidades |
| ------------------ | --------------- | ------------- | --------------- | ------------------------------- | --------------- |
| ***v.0.1.0***      | ***v.0.7.0***   | it7           | CDU.UM.01       | Acceder a los metadatos         | RFC16           |



#### Componente 6: S

| Versión componente | Versión sistema | **Iteración** | **Caso de Uso** | **Descripción del Caso de Uso**       | Funcionalidades        |
| ------------------ | --------------- | ------------- | --------------- | ------------------------------------- | ---------------------- |
| ***v.0.1.0***      | ***v.0.1.0***   | it1           | CDU.S.01        | Procesar y almacenar proyectos        | RFS1, RFS2, RFS3, RFS4 |
| ***v.0.2.0***      | ***v.0.2.0***   | it2           | CDU.S.02        | Procesar estado de trabajos y tareas  | RFS5, RFS6, RFS7       |
| ***v.0.3.0***      | ***v.0.3.0***   | it3           | CDU.S.05        | Controlar el acceso                   | RFS12                  |
| ***v.0.4.0***      | ***v.0.4.0***   | it4           | CDU.S.03        | Validar y registrar datos y metadatos | RFS8, RFS9             |
| ***v.0.5.0***      | ***v.0.5.0***   | it5           | CDU.S.04        | Procesar y proporcionar información   | RFS10, RFS11           |
| ***v.0.6.0***      | ***v.0.6.0***   | it6           | CDU.S.06        | Generar mediciones de calidad         | RFS13, RFS14, RFS15    |
| ***v.0.7.0***      | ***v.0.7.0***   | it7           | CDU.S.07        | Proveer acceso a los metadatos        | RFS16                  |



## Ramificación

Para gestionar el flujo de trabajo en el desarrollo de MDX, establecemos el siguiente esquema de ramas:

| Rama         | Descripción                                                  |
| ------------ | ------------------------------------------------------------ |
| **master**   | Rama de producción para versiones finales y estables.        |
| **develop**  | Rama de desarrollo general.                                  |
| **hotfixes** | Rama de correcciones urgentes de errores de la rama `master`. |
| **releases** | Ramas de pre-producción para pruebas y revisión antes de la fusión en `master`. |
| **features** | Ramas creada desde `develop` para el desarrollo de funcionalidades que se añadirán a `develop`. |

De esta manera, el espacio de trabajo común será develop, y cuando se quiera desarrollar una funcionalidad específica, se añadirá una rama de features dentro.

Cada uno de los subsistemas del proyecto tiene su propia rama bajo `develop`, para aislar el desarrollo en cada módulo de la aplicación:

| Rama               | Función                                                      |
| ------------------ | ------------------------------------------------------------ |
| **pd/develop**     | Recoger el desarrollo de los CDU del Propietario de los Datos. |
| **id/develop**     | Recoger el desarrollo de los CDU del Implicados en los Datos. |
| **gs/develop**     | Recoger el desarrollo de los CDU de los Gestores de Seguridad. |
| **gc/develop**     | Recoger el desarrollo de los CDU de los Gestores de Calidad. |
| **um/develop**     | Recoger el desarrollo de los CDU de los Usuarios de Metadatos. |
| **server/develop** | Recoger el desarrollo de los CDU del sistema central del servidor. |



De esta forma, la estructura de este proyecto se vería así al terminar:

```text
master
|
├── release/v0.5.0-alpha
├── release/v1.0.0-beta
├── release/v1.0.X-final
|
develop
|
├── pd/
│   ├── develop
│   ├── feature/RFC1
│   ├── feature/RFC2
│   ├── feature/RFC3
│   ├── feature/RFC4
│   ├── feature/RFC5
│   ├── feature/RFC6
│   ├── feature/RFC7
│   └── hotfix/correcion1
|
├── id/
│   ├── develop
│   ├── feature/RFC8
│   ├── feature/RFC9
│   ├── feature/RFC10
│   ├── feature/RFC11
│   └── hotfix/correccion2
|
├── gs/
│   ├── develop
│   ├── feature/RFC12
│   └── hotfix/correccion3
|
├── gc/
│   ├── develop
│   ├── feature/RFC13
│   ├── feature/RFC14
│   ├── feature/RFC15
│   └── hotfix/correccion4
|
├── um/
│   ├── develop
│   ├── feature/RFC16
│   └── hotfix/correccion5
|
└── server/
    ├── develop
    ├── feature/RFS1
    ├── feature/RFS2
    ├── feature/RFS3
    ├── feature/RFS4
    ├── feature/RFS5
    ├── feature/RFS6
    ├── feature/RFS7
    ├── feature/RFS8
    ├── feature/RFS9
    ├── feature/RFS10
    ├── feature/RFS11
    ├── feature/RFS12
    ├── feature/RFS13
    ├── feature/RFS14
    ├── feature/RFS15
    ├── feature/RFS16
    └── hotfix/correccion6
```



Y así es como interactuarán entre sí las diferentes ramas:

![image](https://github.com/user-attachments/assets/fa19916c-1109-41e9-af19-c93acc70c1dd)


## Construcción del sistema

Para integrar y construir el sistema, se empleará **Maven** como herramienta de construcción. Esto permitirá compilar y enlazar los componentes de cada sistema en un único ejecutable, garantizando la integración de todas las dependencias en cada iteración de desarrollo.



## Planificación de versiones y liberalización

Siguiendo la planificación de iteraciones establecida al principio de este documento, el sistema MDX se liberará en tres versiones principales:

- **Versión Alpha** (**v.0.5.0-alpha**), que saldrá en la **Iteración 5**, e integrará las versiones de los distintos sistemas desarrollados hasta esta iteración.

- **Versión Beta** (**v.1.0.0-beta**), que saldrá en la **Iteración 7**, e incluirá las correcciones de la versión Alpha, la integración de los componentes restantes y pruebas adicionales.

- **Versión Final** (**v.1.0.X-final**), que saldrá en la **Iteración final**, después de corregir todos los defectos detectados en la versión Beta y al finalizar el periodo de garantía con el cliente.



Por tanto, se seguirá el siguiente calendario para el lanzamiento de estas versiones y las anteriores:

| Iteración | Versión           | Fecha de liberalización |
| --------- | ----------------- | ----------------------- |
| it1       | **v.0.1.0**       | 11/10/2024              |
| it2       | **v.0.2.0**       | 18/10/2024              |
| it3       | **v.0.3.0**       | 25/10/2024              |
| it4       | **v.0.4.0**       | 05/11/2024              |
| it5       | **v.0.5.0-alpha** | 12/11/2024              |
| it6       | **v.0.6.0**       | 18/11/2024              |
| it7       | **v.1.0.0-beta**  | 22/11/2024              |
| itf       | **v.1.0.X-final** | 16/12/2024              |