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

- **CDU.GS.01: **Gestionar permisos de acceso
  - **RFC12:** Administrar permisos de acceso

- **CDU.S.05 **Controlar el acceso
  - **RF12: **Controlar y aplicar permisos de acceso
  - 

Y se han añadido como el flujo de eventos de cada caso de uso:

- **CDU.GS.01:**

![Flujo eventos GS](C:\Users\María Belén\OneDrive - Universidad de Castilla-La Mancha\ISO2\Laboratorio\Flujo eventos GS.png)

- **CDU.S.05:**
  ![Requisitos 2](https://github.com/user-attachments/assets/3a19d50f-207d-4f5c-b351-3152ea3144fb)


## Análisis

Ya enfocándonos en cómo va a ser la estructura que vamos a seguir en la implementación, utilizaremos el diagrama de clases de análisis para identificar y organizar las clases principales y sus relaciones.

Establecemos así las siguientes clases:

- **CDU.GS.01:**

- **IGestorSeguridad:** Es una clase que actúa como interfaz que representa las acciones que puede realizar el Gestor de Seguridad, como administrar permisos de acceso.

- **IServidor:** Es una clase interfaz que permite la comunicación entre el cliente y el servidor.

- **ControlPermisos:** Es una clase de control que gestiona los permisos de acceso, actuando como intermediario entre el Gestor de Seguridad y las entidades del sistema.

- **ServidorPermisos:** Es una clase entidad que almacena los permisos de acceso que se deben administrar.

![AnalisisGS](C:\Users\María Belén\OneDrive - Universidad de Castilla-La Mancha\ISO2\Laboratorio\AnalisisGS.png)

- **CDU.S.05:**

- **IServidorPermisos:** Actúa como un punto de entrada al servidor para la gestión de permisos.

- **ControladorServidor:** Controla las operaciones de permisos del servidor, implementando la lógica del negocio.

- **ServidorBaseDatos:** Gestionar el almacenamiento persistente de los permisos y usuarios.

- **LogsSeguridad:** Registrar todas las operaciones relacionadas con la seguridad para cumplir con auditorías o revisiones.

![Analisis2](https://github.com/user-attachments/assets/5ea0af08-e6cb-44d2-9e3a-50571f7298af)

## Diseño

![DiseñoGS](C:\Users\María Belén\OneDrive - Universidad de Castilla-La Mancha\ISO2\Laboratorio\DiseñoGS.png)
![Diseño2](https://github.com/user-attachments/assets/b00cea22-dfb5-4de6-b85a-a364d37018bb)


