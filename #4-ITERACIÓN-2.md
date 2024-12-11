

# Iteración 2

## Funcionalidades

**Iteración 2**

- **Componente 1**

| Iteración | **Caso de Uso** | **Descripción**              | Funcionalidades                                  |
| --------- | --------------- | ---------------------------- | ------------------------------------------------ |
| **it2**   | **CDU.PD.02**   | Control de trabajo y tareas. | - **RFC5**<br />- **RFC6**<br />- **RFC7**<br /> |

- **Componente 6**

| Iteración | **Caso de Uso** | **Descripción**                        | Requisitos                                       |
| --------- | --------------- | -------------------------------------- | ------------------------------------------------ |
| **it2**   | **CDU.S.02**    | Procesar estados de trabajos y tareas. | - **RFS5**<br />- **RFS6**<br />- **RFS7**<br /> |



## Diagrama de casos de uso

![image](https://github.com/user-attachments/assets/fe049f41-6b29-42a9-9e4b-8bda037c76b8)

![image](https://github.com/user-attachments/assets/64f246fb-dbcb-4563-aa23-b3db44b5a400)

## Requisitos

Analizando los requisitos funcionales que forman parte de los casos de uso que vamos a desarrollar en esta iteración tenemos:


- **CDU.PD.02**: Control de trabajo y tareas

  - **RFC5:** Aprobar o rechazar flujos de trabajo

  - **RFC6:** Asignar tareas

  - **RFC7:** Finalizar proyectos

- **CDU.S.02:** Procesar y almacenar proyectos

  - **RFS5:** Confirmar aprobación o rechazo

  - **RFS6:** Enviar y actualizar tareas

  - **RFS7:** Confirmar cierre de proyectos


Y se han añadido como el flujo de eventos de cada caso de uso:

- **CDU.PD.02:**

![image](https://github.com/user-attachments/assets/5b000b4d-2743-4fef-8a00-42a245c3df5c)


- **CDU.S.02:**

![image](https://github.com/user-attachments/assets/10f491a3-dc13-4ce1-8584-6e2ff8a086e9)


## Análisis

Ya enfocándonos en cómo va a ser la estructura que vamos a seguir en la implementación, utilizaremos el diagrama de clases de análisis para identificar y organizar las clases principales y sus relaciones.

Establecemos así las siguientes clases:

- **CDU.PD.02:**

  - **IPropietarioDatos:** Es una clase que actúa como interfaz que representa las acciones que puede realizar el Propietario de los datos, como configurar el proyecto o gestionar los colaboradores.

  - **IServidor:** Es una clase que permite la comunicación entre el cliente y el servidor.

  - **ControlTareas:** Es una clase de control encargada de gestionar los flujos de trabajo y las tareas asociadas a un proyecto. Actúa como un intermediario entre el propietario de los datos (a través de la interfaz IPropietarioDatos) y los sistemas de almacenamiento de datos, como Tarea y FlujoTrabajo. Esta clase coordina la creación, asignación y finalización de tareas dentro de un flujo de trabajo.

  - **Tarea:** Representa una unidad de trabajo dentro de un proyecto. Es una clase entidad que contiene los atributos necesarios para describir una tarea, como su descripción, estado y los colaboradores asignados a ella. Permite gestionar el ciclo de vida de una tarea dentro de un flujo de trabajo

  - **FlujoTrabajo:** Representa el flujo o ciclo de vida de una tarea dentro de un proyecto. Contiene las etapas por las que pasa una tarea a lo largo de su ejecución. Esta clase es fundamental para coordinar y gestionar el progreso de las tareas dentro de un proyecto, indicando su estado, prioridad y secuencia

   ![image](https://github.com/user-attachments/assets/1b3fd97f-4388-4013-90fe-4f69838f3d2c)

  

- **CDU.S.02:**

  - **ISistemaMDX:** Clase que actúa como la interfaz de comunicación entre el organizador de proyectos y el servidor.
  - **ControlServidor:** Es una clase de control que se encarga de administrar los permisos de acceso a los datos, clasificaciones y autorizaciones en el servidor.
  - **ConectorOrigen:** Es una clase que representa la conexión con orígenes de datos externos, como bases de datos o repositorios.

  - **ProyectoServidor:** Es una clase que gestiona la configuración y almacenamiento del proyecto a nivel de servidor.
  - **TareaServidor:** Representa las tareas relacionadas con la gestión de proyectos en el servidor. Es responsable de manejar y gestionar las tareas asociadas con los proyectos en el servidor, incluyendo el procesamiento de tareas pendientes, la actualización del estado de las tareas y la confirmación de su finalización.



   ![image](https://github.com/user-attachments/assets/e816f7be-d067-489c-9bd0-aeef739c9fae)




## Diseño

![image](https://github.com/user-attachments/assets/5cd1340a-007c-40b7-9508-1c1ce5c8e86f)
![image](https://github.com/user-attachments/assets/05f949a2-3f3a-4a20-8912-eb799a0d855a)

## Implementación

En esta iteración, se desarrollan las funcionalidades relacionadas con los casos de uso **CDU.PD.02** y **CDU.S.02**, organizando el código en componentes y ramas específicas de trabajo. Este diseño se centra en implementar y organizar las clases, interfaces y controladores necesarias para cubrir los requisitos funcionales y estructurales definidos.

**Realizado el 28 de noviembre por Alejandro**

---

**Planificación y Organización del Trabajo**

**División de Grupos**

| **Grupo de Trabajo**  | **Funcionalidades**                        | **Responsables**       | **Issue de Trabajo** |
|------------------------|--------------------------------------------|------------------------|-----------------------|
| Grupo de trabajo 1 y 3    | RFC5, RFC6, RFC7, RFS5, RFS6, RFS7        | Alejandro, Elías y Jesús | [#G1](https://github.com/AlejandroFernandezMunoz/ISO2-LAB-C03/issues/7) y [#G3](https://github.com/AlejandroFernandezMunoz/ISO2-LAB-C03/issues/9)                  |

---

**Ramas de Trabajo**

- **Rama de Features:**
  - **CDU.PD.02:** Control de trabajo y tareas  
    *(feature/CDU.PD.02)*  
    [Rama de Features - CDU.PD.02](https://github.com/AlejandroFernandezMunoz/ISO2-LAB-C03/tree/pd/feature/CDU.PD.02)
  - **CDU.S.02:** Procesar estados de trabajos y tareas  
    *(feature/CDU.S.02)*
     [Rama de Features - CDU.S.02](https://github.com/AlejandroFernandezMunoz/ISO2-LAB-C03/tree/server/feature/CDU.S.02)

- **Rama de Desarrollo (Integración Final):**
  - **develop**
    [Rama de Develop](https://github.com/AlejandroFernandezMunoz/ISO2-LAB-C03/tree/develop)

## Pruebas

Realizamos una serie de pruebas con prints y entradas de teclado de manera tentativa para comprobar si todas las funcionalidades que se pretendía implementar funcionaban como se esperaban. 

A falta de seguir avanzando con las siguientes iteraciones, se obtienen buenos resultados. Estas pruebas, según se avance, se realizarán mediante pruebas formales.


