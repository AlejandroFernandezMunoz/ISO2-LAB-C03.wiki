# Iteración 5



## Funcionalidades

**Iteración 5**

- **Componente 2**

| Iteración | **Caso de Uso** | **Descripción**                   | Funcionalidades                    |
| --------- | --------------- | --------------------------------- | ---------------------------------- |
| **it5**   | **CDU.ID.02**   | Obtener informacion para análisis | - **RFC10**<br />- **RFC11**<br /> |

- **Componente 6**

| Iteración | **Caso de Uso** | **Descripción**                     | Requisitos                         |
| --------- | --------------- | ----------------------------------- | ---------------------------------- |
| **it5**   | **CDU.S.04**    | Procesar y proporcionar información | - **RFS10**<br />- **RFS11**<br /> |



## Diagrama de casos de uso

![image](https://github.com/user-attachments/assets/577a4573-7417-42c1-be33-7d4edb2c4bac)

![image](https://github.com/user-attachments/assets/ad9c7caa-60f8-45ca-a3f1-975da65422d3)

## Requisitos

Analizando los requisitos funcionales que forman parte de los casos de uso que vamos a desarrollar en esta iteracción tenemos:


- **CDU.ID.02**: **Obbtener información para análisis

  - **RFC10:** Descubrir datos en los repositorios

  - **RFC11:** Solicitar informes de calidad de datos



- **CDU.S.04:** 

  - **RFS10:** Procesar descubrimiento de datos en los repositorios

  - **RFS11:** Procesar solicitud de informe de calidad



Y se han añadido como el flujo de eventos de cada caso de uso:

- **CDU.ID.02:**

![image](https://github.com/user-attachments/assets/4b1cc468-df92-46e3-a33c-9ada9beca4a0)

- **CDU.S.04:**

![image](https://github.com/user-attachments/assets/41d4a377-cab7-4a78-bd32-c7e27e8fe7b1)



## Análisis

Ya enfocándonos en cómo va a ser la estructura que vamos a seguir en la implementación, utilizaremos el diagrama de clases de análisis para identificar y organizar las clases principales y sus relaciones.

Establecemos así las siguientes clases:

- **CDU.ID.02:**

  - **IRepositorio:** Clase interfaz que define las operaciones para interactuar con los repositorios de datos, como descubrir y acceder a los datos.

  - **IServidor:** Es una clase que permite la comunicación entre el cliente y el servidor.

  - **ControlAnalisis:** Es una clase de control que gestiona la configuración y organización de proyectos, actuando como intermediario entre el Propietario de los Datos y las entidades del sistema.

  - **AnalizadorInformes:** Clase encargada de procesar los informes de calidad de los datos y organizar los resultados para análisis.

  - **RepositorioDatos:** Implementación concreta de la interfaz IRepositorio, que maneja el descubrimiento de datos en los repositorios y la solicitud de informes de calidad de los datos.

![image](https://github.com/user-attachments/assets/3eaad0b7-6987-4877-8bff-78841e6f465e)


- **CDU.S.04:**

  - **ISistemaMDX:** Clase que actúa como la interfaz de comunicación entre el organizador de proyectos y el servidor.

  - **ServicioMDX:** Clase que implementa la interfaz IServicioMDX y gestiona las operaciones de procesamiento y generación de informes.

  - **ControlServidor:** Es una clase de control que se encarga de administrar los permisos de acceso a los datos, clasificaciones y autorizaciones en el servidor.

  - **ControlInformes:** Clase de control que gestiona la interacción entre el ServicioMDX y el ProveedorInformes para asegurar que los informes sean generados y proporcionados correctamente.

  - **ProveedorInformes:** Clase encargada de proporcionar los informes de calidad después de ser procesados, sirviendo la información al usuario o sistema.

  - **ConectorOrigen:** Es una clase que representa la conexión con orígenes de datos externos, como bases de datos o repositorios.

![image](https://github.com/user-attachments/assets/e43b23da-bd28-4989-a4d1-bd7530c42fc5)

## Diseño

![MET_CDU ID 02_it5](https://github.com/user-attachments/assets/f9634981-f1a2-4fa2-bf31-3015e7aaa0d1)

![MET_CDU S 04_it5](https://github.com/user-attachments/assets/6b753249-9e61-46ff-be2f-41268fb5c4cd)

