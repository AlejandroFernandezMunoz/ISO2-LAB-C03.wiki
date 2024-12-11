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

Analizando los requisitos funcionales que forman parte de los casos de uso que vamos a desarrollar en esta iteración tenemos:


- **CDU.ID.02**: Obtener información para análisis

  - **RFC10:** Descubrir datos en los repositorios
  - **RFC11:** Solicitar informes de calidad de datos

- **CDU.S.04:** 
  - **RFS10:** Procesar descubrimiento de datos
  - **RFS11:** Generar informes de calidad

Y se han añadido como el flujo de eventos de cada caso de uso:

- **CDU.ID.02:**

![image](https://github.com/user-attachments/assets/bfb309ac-5708-4b23-8b0d-c06f61c190c0)

- **CDU.S.04:**

![image](https://github.com/user-attachments/assets/5db4700d-fcbd-440a-990b-c9d2f7d1e8b5)



## Análisis

Ya enfocándonos en cómo va a ser la estructura que vamos a seguir en la implementación, utilizaremos el diagrama de clases de análisis para identificar y organizar las clases principales y sus relaciones.

Establecemos así las siguientes clases:

- **CDU.ID.02:**

  - **IRepositorio:** Clase interfaz que define las operaciones para interactuar con los repositorios de datos, como descubrir y acceder a los datos.

  - **IServidor:** Es una clase que permite la comunicación entre el cliente y el servidor.

  - **ControlAnalisis:** Es una clase de control que gestiona la configuración y organización de proyectos, actuando como intermediario entre el Propietario de los Datos y las entidades del sistema.

  - **AnalizadorInformes:** Clase encargada de procesar los informes de calidad de los datos y organizar los resultados para análisis.

  - **RepositorioDatos:** Implementación concreta de la interfaz IRepositorio, que maneja el descubrimiento de datos en los repositorios y la solicitud de informes de calidad de los datos.

![image](https://github.com/user-attachments/assets/dcbed918-91bb-42e9-a217-08cac078d2bc)


- **CDU.S.04:**

- **ISistemaMDX:** Clase que actúa como la interfaz de comunicación entre el organizador de proyectos y el servidor.

- **ServicioMDX:** Clase que implementa la interfaz IServicioMDX y gestiona las operaciones de procesamiento y generación de informes.

- **ControlServidor:** Es una clase de control que se encarga de administrar los permisos de acceso a los datos, clasificaciones y autorizaciones en el servidor.

- **ControlInformes:** Clase de control que gestiona la interacción entre el ServicioMDX y el ProveedorInformes para asegurar que los informes sean generados y proporcionados correctamente.

- **ProveedorInformes:** Clase encargada de proporcionar los informes de calidad después de ser procesados, sirviendo la información al usuario o sistema.

- **ConectorOrigen:** Es una clase que representa la conexión con orígenes de datos externos, como bases de datos o repositorios.

![image](https://github.com/user-attachments/assets/947e94b2-b573-43f8-ab6e-3260aafc5d37)

## Diseño

![image](https://github.com/user-attachments/assets/bcae2cc1-e644-42f2-a653-0ca3ac037b28)

![image](https://github.com/user-attachments/assets/d5bbd27e-3868-4f41-8141-3ed4ed5f1f42)


## Implementación

En esta iteración, se desarrollan los casos de uso **CDU.ID.02** y **CDU.S.04**, enfocados en la obtención, procesamiento y provisión de información para análisis. Se implementan funcionalidades específicas para cumplir con los requisitos funcionales en los componentes asignados.

**Realizado el 3 de diciembre por Jesús**

---

**Planificación y Organización del Trabajo**

**División de Grupos**

| **Grupo de Trabajo** | **Funcionalidades**          | **Responsables** | **Issue de Trabajo** |
|----------------------|------------------------------|------------------|----------------------|
| Grupo de trabajo 3    | RFC10, RFC11, RFS10, RFS11   | Elías y Jesús    | [#G3](https://github.com/AlejandroFernandezMunoz/ISO2-LAB-C03/issues/9) |

---

### Ramas de Trabajo

- **Rama de Features:**
  - **CDU.ID.02:** Obtener información para análisis  
    *(feature/CDU.ID.02)*  
    [Rama de Features - CDU.ID.02](https://github.com/AlejandroFernandezMunoz/ISO2-LAB-C03/tree/id/feature/CDU.id.02)
  - **CDU.S.04:** Procesar y proporcionar información  
    *(feature/CDU.S.04)*  
    [Rama de Features - CDU.S.04](https://github.com/AlejandroFernandezMunoz/ISO2-LAB-C03/tree/server/feature/CDU.s.04)

- **Rama de Desarrollo (Integración Final):**
  - **develop**  
    [Rama de Develop](https://github.com/AlejandroFernandezMunoz/ISO2-LAB-C03/tree/develop)

---

## Pruebas

Durante esta iteración, se realizaron pruebas iniciales con el objetivo de verificar que las funcionalidades de obtención y procesamiento de datos fueran efectivas y precisas. Estas pruebas se llevaron a cabo utilizando un enfoque exploratorio, donde se introdujeron diferentes tipos de datos y se verificó su correcta manipulación por parte del sistema.

Aunque las pruebas fueron principalmente informales, los resultados obtenidos han sido prometedores. Se anticipa que las pruebas más formales y automatizadas se llevarán a cabo en fases posteriores para asegurar la robustez del sistema y cubrir diversos casos de uso en el análisis de información.


