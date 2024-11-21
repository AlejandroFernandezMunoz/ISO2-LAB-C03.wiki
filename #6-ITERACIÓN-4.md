


# Iteración 4

## Funcionalidades

**Iteración 4**

- **Componente 2**

| **Iteración** | **Caso de Uso** | **Descripción**            | Funcionalidades            |
| ------------- | --------------- | -------------------------- | -------------------------- |
| **it4**       | **CDU.ID.01**   | Proponer datos y metadatos | - **RFC8**<br />- **RFC9** |

- **Componente 6**

| **Iteración** | **Caso de Uso** | **Descripción**                       | Funcionalidades            |
| ------------- | --------------- | ------------------------------------- | -------------------------- |
| **it4**       | **CDU.S.03**    | Validar y registrar datos y metadatos | - **RFS8**<br />- **RFS9** |



## Diagrama de casos de uso

![image](https://github.com/user-attachments/assets/550d947e-6fe4-4ab3-8d12-4fbd96bc5026)

![image](https://github.com/user-attachments/assets/02eae476-b2cb-449a-880f-4202dd753e8d)

## Requisitos

Se han analizado los requisitos funcionales que abarcan los casos de uso que se desarrollan en esta iteración, que son:

- **CDU.ID.01: **Proponer datos y metadatos
  - **RFC8:** Proponer datos para el mapa de datos

  - **RFC9:** Proponer metadatos
- **CDU.S.03:** Validar y registrar datos y metadatos
  - **RFS8:** Validar y registrar datos propuestos

  - **RFS9:** Registrar metadatos propuestos

Y se han añadido como el flujo de eventos de cada caso de uso:

- **CDU.ID.01:**

![image](https://github.com/user-attachments/assets/94abf2ec-588e-439a-b80b-bf1eabf4c2da)

- **CDU.S.03:**

![image](https://github.com/user-attachments/assets/c2b5fe1c-a26a-4363-9dbf-cddf2e35fca2)

## Análisis

Ya enfocándonos en cómo va a ser la estructura que vamos a seguir en la implementación, utilizaremos el diagrama de clases de análisis para identificar y organizar las clases principales y sus relaciones.

Establecemos así las siguientes clases:

- **CDU.ID.01:**

- **IImplicadoDatos:** Es una clase que actúa como interfaz que representa las acciones que puede realizar el Implicado en los datos, como proponer datos y metadatos.

- **IServidor:** Es una clase interfaz que permite la comunicación entre el cliente y el servidor.

- **ControlDatos:** Es una clase de control que gestiona la entrada de los datos y metadatos propuestos por los usuarios, actuando como intermediario entre el Implicado en los datos y las entidades del sistema.

- **MapaDatos:** Es una clase entidad que almacena tanto los datos como los metadatos que se proponen.

![image](https://github.com/user-attachments/assets/e276a3e2-1c23-4139-b49c-c12bec50ece1)

- **CDU.S.03:**

- **ISistemaMDX:** Es una clase que actúa como la interfaz de comunicación entre el Gestor de los datos y el servidor.

- **ControlServidor**: Es una clase de control que se encarga de administrar los permisos de acceso a los datos, clasificaciones y autorizaciones en el servidor.

- **ServidorDatos**: Es una clase entidad que gestiona la configuración y almacenamiento de los datos existentes.

![image](https://github.com/user-attachments/assets/25002cec-e3e1-47b3-aa5a-9a2f393ddb25)


## Diseño

CDU.ID.01:

![image](https://github.com/user-attachments/assets/f1ef7a22-132b-457a-aea7-1e33fdfb0d87)

CDU.S.03:

![image](https://github.com/user-attachments/assets/d66c38b5-710a-4e53-ade6-bfb80bbb8563)
