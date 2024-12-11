# Iteración 7

## Funcionalidades

**Iteración 7**

- **Componente 5**

| Iteración | **Caso de Uso** | **Descripción**         | Funcionalidades |
| --------- | --------------- | ----------------------- | --------------- |
| **it7**   | **CDU.UM.01**   | Acceder a los metadatos | -**RFC16**      |

- **Componente 6**

| Iteración | **Caso de Uso** | **Descripción**                | Requisitos  |
| --------- | --------------- | ------------------------------ | ----------- |
| **it7**   | **CDU.S.07**    | Proveer acceso a los metadatos | - **RFS16** |



## Diagrama de casos de uso

![image](https://github.com/user-attachments/assets/60a3a14e-0691-4b0d-84f0-d7f48127fe78)

![image](https://github.com/user-attachments/assets/20aaaacb-9b25-4381-b4fe-70a54296dcca)

## Requisitos

Se han analizado de forma exhaustiva los requisitos funcionales que abarcan los casos de uso que se desarrollan en esta iteración, los cuales están directamente relacionados con la gestión y el acceso a los metadatos del sistema. Los casos de uso identificados para la iteración son los siguientes:

- **CDU.UM.01:** Acceder a los metadatos
  - **RFC16:** Acceder a los metadatos

- **CDU.S.07:** Proveer acceso a los metadatos
  - **RFS16:** Proveer acceso a los metadatos

Y se han añadido como el flujo de eventos de cada caso de uso:

- **CDU.UM.01:**

![image](https://github.com/user-attachments/assets/e600519c-237e-40df-af8d-000249ec5e0c)



- **CDU.S.07:**


![image](https://github.com/user-attachments/assets/bbfd81ac-f0b5-4194-a3be-b4b5364f8f0b)


## Análisis

En esta iteración, el objetivo principal es la gestión de los metadatos, implementando funcionalidades que permitan el acceso eficiente a estos datos y su disponibilidad para los usuarios interesados.

Establecemos así las siguientes clases:

- **CDU.UM.01:**

  - **IUsuarioConsulta:**
    Interfaz que permite a los usuarios externos acceder a los metadatos disponibles en el sistema.

  - **ControlMetadatos:**
    Clase de control que administra las operaciones relacionadas con la recuperación de metadatos. Incluye validaciones de permisos, manejo de solicitudes y registro de actividades.

  - **RepositorioMetadatos:**
    Clase que maneja la conexión con el almacenamiento de metadatos, permitiendo la consulta y recuperación de los mismos.

![image](https://github.com/user-attachments/assets/b4c18c5b-4671-4416-8d54-fc361c65d659)

**CDU.S.07:**

- **ISistemaMDX:**
  Interfaz que actúa como el punto de comunicación entre los usuarios y el sistema, gestionando las solicitudes de acceso a los metadatos.

- **ControlMetadatos:**
  Clase que organiza la lógica operativa para brindar acceso a los metadatos, reutilizando funciones del RepositorioMetadatos.

- **GestorExportacion:**
  Clase que facilita la exportación de metadatos a formatos utilizables, asegurando que los datos sean compatibles con sistemas externos.

- **RepositorioMetadatos:**
  Clase que maneja la conexión con el almacenamiento de metadatos, permitiendo la consulta y recuperación de los mismos.

  
![image](https://github.com/user-attachments/assets/578eb6ea-5fe1-43ab-a7db-5f66e1b7f703)

## Diseño

![image](https://github.com/user-attachments/assets/d69ca649-331c-4f84-a82e-29939d4ffddb)

![image](https://github.com/user-attachments/assets/fa12b922-bbc2-4ac0-97be-74731d678f93)


## Implementación

En la Iteración 7, se abordan los casos de uso **CDU.UM.01** y **CDU.S.07**, centrados en la gestión y provisión de acceso a los metadatos dentro del sistema. Esto asegura que los usuarios puedan consultar metadatos de manera eficiente y que el sistema facilite el acceso de manera segura.

**Realizado el 10 de diciembre por Alejandro**

---

**Planificación y Organización del Trabajo**

**División de Grupos**

| **Grupo de Trabajo** | **Funcionalidades** | **Responsables** | **Issue de Trabajo** |
|----------------------|---------------------|------------------|----------------------|
| Grupo de trabajo 1    | RFC16, RFS16        | Alejandro        | [#G1](https://github.com/AlejandroFernandezMunoz/ISO2-LAB-C03/issues/7) |

---

**Ramas de Trabajo**

- **Rama de Features:**
  - **CDU.UM.01:** Acceso y consulta de metadatos  
    *(feature/CDU.UM.01)*  
    [Rama de Features - CDU.UM.01](https://github.com/AlejandroFernandezMunoz/ISO2-LAB-C03/tree/um/feature/CDU.UM.01)
  - **CDU.S.07:** Gestión y provisión de metadatos  
    *(feature/CDU.S.07)*  
    [Rama de Features - CDU.S.07](https://github.com/AlejandroFernandezMunoz/ISO2-LAB-C03/tree/server/feature/CDU.S.07)

- **Rama de Desarrollo (Integración Final):**
  - **develop**  
    [Rama de Develop](https://github.com/AlejandroFernandezMunoz/ISO2-LAB-C03/tree/develop)

---

## Pruebas

Para validar las funcionalidades implementadas, se realizaron pruebas preliminares de acceso y consulta de metadatos. Estas pruebas incluyeron la verificación del acceso seguro y eficiente a los metadatos por parte de los usuarios. 

Se obtuvieron resultados satisfactorios, demostrando que los usuarios pueden consultar los metadatos sin problemas de rendimiento o seguridad. Sin embargo, se seguirán realizando pruebas adicionales conforme avanzan las iteraciones, enfocándose en aspectos más específicos como la escalabilidad del sistema y su seguridad a gran escala.



