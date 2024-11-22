# Iteración 3

## Funcionalidades

**Iteración 3**

- **Componente 3**

| **Iteración** | **Caso de Uso** | **Descripción**              | Funcionalidades |
| ------------- | --------------- | ---------------------------- | --------------- |
| **it3**       | **CDU.GS.01**   | Gestionar permisos de acceso | - **RFC12**     |


- **Componente 6**

| **Iteración** | **Caso de Uso** | **Descripción**     | Funcionalidades |
| ------------- | --------------- | ------------------- | --------------- |
| **it3**       | **CDU.S.05**    | Controlar el acceso | - **RFS12**     |

## Diagrama de casos de uso

![image](https://github.com/user-attachments/assets/617181c6-45f4-4a50-b67c-ebfec42b3775)

![image](https://github.com/user-attachments/assets/133bebbf-2251-41bc-9233-54fb9e0ea0a6)


## Requisitos

Se han analizado los requisitos funcionales que abarcan los casos de uso que se desarrollan en esta iteración, que son:

- **CDU.GS.01:** Gestionar permisos de acceso
  - **RFC12:** Administrar permisos de acceso

- **CDU.S.05:** Controlar el acceso
  - **RFS12:** Controlar y aplicar permisos de acceso

Y se han añadido como el flujo de eventos de cada caso de uso:

- **CDU.GS.01:**

    ![image](https://github.com/user-attachments/assets/35c60b43-fa14-4dbf-b664-ddba9e4e5798)

- **CDU.S.05:**

    ![image](https://github.com/user-attachments/assets/a2f55406-aa85-46d9-9b81-5ac75e122a37)


## Análisis

Ya enfocándonos en cómo va a ser la estructura que vamos a seguir en la implementación, utilizaremos el diagrama de clases de análisis para identificar y organizar las clases principales y sus relaciones.

Establecemos así las siguientes clases:

- **CDU.GS.01:**
  - **IGestorSeguridad:** Es una clase que actúa como interfaz que representa las acciones que puede realizar el Gestor de Seguridad, como administrar permisos de acceso.

  - **IServidor:** Es una clase interfaz que permite la comunicación entre el cliente y el servidor.

  - **ControlPermisos:** Es una clase de control que gestiona los permisos de acceso, actuando como intermediario entre el Gestor de Seguridad y las entidades del sistema.

  - **ServidorPermisos:** Es una clase entidad que almacena los permisos de acceso que se deben administrar.

![image](https://github.com/user-attachments/assets/c916e2b5-6ae2-4842-938d-0cc35ed588bd)

**CDU.S.05:**

- **IServidorPermisos:** Es una interfaz que define los métodos y acciones que el sistema puede realizar para interactuar con el servidor en relación con la gestión de permisos. Representa el punto de entrada para el cliente (usuario o componente externo) que necesita gestionar permisos.

- **ControladorServidor:**  Clase de control que se encarga de procesar las solicitudes relacionadas con la gestión de permisos. Implementa la lógica del negocio para asegurar que las operaciones se realicen según las reglas de seguridad.

- **ServidorBaseDatos:** Clase entidad que representa el almacenamiento persistente de los datos relacionados con los permisos y usuarios del sistema. Es el componente que interactúa directamente con la base de datos.

- **LogsSeguridad:** Clase entidad encargada de registrar todas las operaciones relacionadas con los permisos y seguridad. Estos registros permiten realizar auditorías y revisiones del sistema para cumplir con normativas o identificar posibles brechas de seguridad.

![image](https://github.com/user-attachments/assets/1af162d4-2d80-4505-bf24-e038ce55591b)

## Diseño

![image](https://github.com/user-attachments/assets/a5012391-d662-4afc-b6f3-f61db527f964)
![image](https://github.com/user-attachments/assets/eef0ee44-1f7d-417a-b3aa-7bd203a39e94)


