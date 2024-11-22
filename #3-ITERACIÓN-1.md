

# Iteración 1

## Funcionalidades

**Iteración 1**

- **Componente 1**

| Iteración | **Caso de Uso** | **Descripción**                  | Funcionalidades                                            |
| --------- | --------------- | -------------------------------- | ---------------------------------------------------------- |
| **it1**   | **CDU.PD.01**   | Configurar y organizar proyectos | - **RFC1**<br />- **RFC2**<br />- **RFC3**<br />- **RFC4** |

- **Componente 6**

| Iteración | **Caso de Uso** | **Descripción**                | Requisitos                                                 |
| --------- | --------------- | ------------------------------ | ---------------------------------------------------------- |
| **it1**   | **CDU.S.01**    | Procesar y almacenar proyectos | - **RFS1**<br />- **RFS2**<br />- **RFS3**<br />- **RFS4** |



## Diagrama de casos de uso

![image](https://github.com/user-attachments/assets/6395a300-b001-40f3-a333-4397d93665f3)

![image](https://github.com/user-attachments/assets/b69e9dd2-edd1-442b-8223-9c338adabf48)

## Requisitos

Se han analizado los requisitos funcionales que abarcan los casos de uso que se desarrollan en esta iteración, que son:

- **CDU.PD.01: **Configurar y organizar proyectos

  - **RFC1:** Configurar proyectos

  - **RFC2:** Incorporar colaboradores

  - **RFC3:** Clasificar y categorizar datos

  - **RFC4:** Seleccionar orígenes de datos

- **CDU.S.01:** Procesar y almacenar proyectos

  - **RFS1:** Procesar configuración de proyectos

  - **RFS2:** Gestionar permisos de colaboradores

  - **RFS3:** Validar clasificación de datos

  - **RFS4:** Conectar a orígenes de datos

Y se han añadido como el flujo de eventos de cada caso de uso:

- **CDU.PD.01:**

![image](https://github.com/user-attachments/assets/ef8ce2aa-40b6-421c-8e04-a23b9581f9d0)

- **CDU.S.01:**

![image](https://github.com/user-attachments/assets/93484e9b-62e5-4fed-99ac-97095a40bac3)


## Análisis

Ya enfocándonos en cómo va a ser la estructura que vamos a seguir en la implementación, utilizaremos el diagrama de clases de análisis para identificar y organizar las clases principales y sus relaciones.

Establecemos así las siguientes clases:

- **CDU.PD.01:**

  - **IPropietarioDatos:** Es una clase que actúa como interfaz que representa las acciones que puede realizar el Propietario de los datos, como configurar el proyecto o gestionar los colaboradores.

  - **IServidor:** Es una clase que permite la comunicación entre el cliente y el servidor.

  - **ControlProyectos:** Es una clase de control que gestiona la configuración y organización de proyectos, actuando como intermediario entre el Propietario de los Datos y las entidades del sistema.

  - **Proyecto:** Es una clase entidad que contiene los datos esenciales de un proyecto, como el nombre, categorías y estado.

  - **Colaborador:** Es una clase entidad que representa a un colaborador del proyecto, almacenando su nombre, rol y permisos.   

![image](https://github.com/user-attachments/assets/b1e0a139-b39d-40b4-9a26-21393399d42b)

- **CDU.S.01:**

  - **ISistemaMDX:** Clase que actúa como la interfaz de comunicación entre el organizador de proyectos y el servidor.
  - **ControlServidor:** Es una clase de control que se encarga de administrar los permisos de acceso a los datos, clasificaciones y autorizaciones en el servidor.
  - **ConectorOrigen:** Es una clase que representa la conexión con orígenes de datos externos, como bases de datos o repositorios.

  - **ProyectoServidor:** Es una clase que gestiona la configuración y almacenamiento del proyecto a nivel de servidor.

![image](https://github.com/user-attachments/assets/dd597b87-34dd-4adf-ac34-2a2c20a1f4a3)



## Diseño

![image](https://github.com/user-attachments/assets/0afd0b1c-fbf7-4de1-bda3-f3cc1cc1ef35)

![image](https://github.com/user-attachments/assets/ba4717cb-f25f-4026-a055-2a4928cac340)


## Implementación

Para llevar a cabo la implementación se ha trabajado con Eclipse y con Maven, y las funcionalidades a llevar a cabo dentro de cada caso de uso se han repartido de la siguiente manera:

| **Grupo de Trabajo** | **Funcionalidades**        | **Responsables**       | **Issue de Trabajo** |
|-----------------------|---------------------------|-------------------------|--------------------|
| Grupo de trabajo 1    | RFC1, RFC2, RFS3         | Alejandro y Lucía       | [#G1](https://github.com/AlejandroFernandezMunoz/ISO2-LAB-C03/issues/7)                 |
| Grupo de trabajo 2    | RFC3, RFC4, RFS4         | Arturo y Belén          | [#G2](https://github.com/AlejandroFernandezMunoz/ISO2-LAB-C03/issues/8)                 |
| Grupo de trabajo 3    | RFS1, RFS2               | Jesús y Elías           | [#G3](https://github.com/AlejandroFernandezMunoz/ISO2-LAB-C03/issues/9)                 |


Donde los números al lado de los grupos son el issue que se crea para cada grupo de trabajo para poder resolver los asuntos que conciernan a esas funcionalidades o problemas, que se cierran una vez se consigue implementar todo con éxito.

Y la manera de trabajar con los casos de uso que corresponden a esta iteración se ha dividido en las siguientes ramas de GitHub:

- [Rama de Features - CDU.PD.01](https://github.com/AlejandroFernandezMunoz/ISO2-LAB-C03/tree/pd/feature/CDU.PD.01)
- [Rama de Features - CDU.S.01](https://github.com/AlejandroFernandezMunoz/ISO2-LAB-C03/tree/server/feature/CDU.S.01)

Y el resultado obtenido de ambas, una vez terminado, se ha fusionado en la rama de develop:

- [Rama de Develop](https://github.com/AlejandroFernandezMunoz/ISO2-LAB-C03/tree/develop)

## Pruebas
Realizamos una serie de pruebas con prints y con entradas de teclado de manera tentativa para comprobar si todas las funcionalidades que se pretendía implementar funcionaban como se esperaban, en las que, a falta de seguir avanzando con las siguientes iteraciones, se obtienen buenos resultados. Estas pruebas, según se avance, se harán mediante pruebas formales.