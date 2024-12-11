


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

- **CDU.ID.01:** Proponer datos y metadatos
  - **RFC8:** Proponer datos para el mapa
  - **RFC9:** Proponer metadatos

- **CDU.S.03:** Validar y registrar datos y metadatos
  - **RFS8:** Validar y registrar datos propuestos
  - **RFS9:** Registrar metadatos propuestos

Y se han añadido como el flujo de eventos de cada caso de uso:

- **CDU.ID.01:**

![image](https://github.com/user-attachments/assets/b70f157f-aa70-4aa8-8b96-777e96f21019)

- **CDU.S.03:**

![image](https://github.com/user-attachments/assets/4be19f32-ea41-4094-8747-35b4f1c20ce9)

## Análisis

Ya enfocándonos en cómo va a ser la estructura que vamos a seguir en la implementación, utilizaremos el diagrama de clases de análisis para identificar y organizar las clases principales y sus relaciones.

Establecemos así las siguientes clases:

- **CDU.ID.01:**

  - **IImplicadoDatos:** Es una clase que actúa como interfaz que representa las acciones que puede realizar el Implicado en los datos, como proponer datos y metadatos.

  - **ControlPropuesta:** Clase de control que gestiona la lógica relacionada con la propuesta de datos y metadatos. Valida la información antes de procesarla.

  - **GestorPropuesta:** Clase de control que organiza y almacena las propuestas realizadas en el sistema para su evaluación y posterior aprobación.

  - **RepositorioPropuestas:** Clase entidad que representa el almacenamiento persistente de las propuestas de datos y metadatos realizadas.

![image](https://github.com/user-attachments/assets/d9ea17e2-9c5b-4516-9df7-3741def2e42f)

**CDU.S.03:**

- **ISistemaMDX:** Es una clase que actúa como la interfaz de comunicación entre el Gestor de los datos y el servidor.

- **ControlServidor**: Es una clase de control que se encarga de administrar los permisos de acceso a los datos, clasificaciones y autorizaciones en el servidor.

- **ServidorDatos**: Es una clase entidad que gestiona la configuración y almacenamiento de los datos existentes.

- **GestorDatos:** Clase de control que organiza la lógica específica para procesar los datos (transformación, análisis, preparación).

- **RepositorioDatos:** Clase entidad que representa el almacenamiento físico de los datos en una base de datos o sistema externo.

![image](https://github.com/user-attachments/assets/26a06729-ae2d-4edb-b275-8e872dd927ff)


## Diseño


![image](https://github.com/user-attachments/assets/2d4faa19-9a93-44c0-b6d5-55f55642b96e)

![image](https://github.com/user-attachments/assets/afd5fe6e-504a-466f-8714-b34f102ad2e1)


## Implementación

En esta iteración se abordan las funcionalidades correspondientes a los casos de uso **CDU.ID.01** y **CDU.S.03**, relacionadas con la propuesta, validación y registro de datos y metadatos. Se desarrollan clases, interfaces y controladores organizados en los componentes definidos, cubriendo así los requisitos establecidos.

**Realizado el 1 de diciembre por Belén**

---

**Planificación y Organización del Trabajo**

**División de Grupos**

| **Grupo de Trabajo** | **Funcionalidades**           | **Responsables** | **Issue de Trabajo** |
|-----------------------|-------------------------------|------------------|----------------------|
| Grupo de trabajo 2    | RFC8, RFC9, RFS8, RFS9       | Belén            | [#G2](https://github.com/AlejandroFernandezMunoz/ISO2-LAB-C03/issues/8) |

---

**Ramas de Trabajo**

- **Rama de Features:**
  - **CDU.ID.01:** Propuesta de datos y metadatos  
    *(feature/CDU.ID.01)*  
    [Rama de Features - CDU.ID.01](https://github.com/AlejandroFernandezMunoz/ISO2-LAB-C03/tree/id/feature/CDU.ID.01)
  - **CDU.S.03:** Validación y registro de datos y metadatos  
    *(feature/CDU.S.03)*  
    [Rama de Features - CDU.S.03](https://github.com/AlejandroFernandezMunoz/ISO2-LAB-C03/tree/server/feature/CDU.S.03)

- **Rama de Desarrollo (Integración Final):**
  - **develop**  
    [Rama de Develop](https://github.com/AlejandroFernandezMunoz/ISO2-LAB-C03/tree/develop)

---

## Pruebas

Durante esta iteración, se llevaron a cabo pruebas preliminares mediante simulaciones y verificaciones rápidas para asegurar que las funcionalidades clave estuvieran operando según lo esperado. Estos tests iniciales se realizaron utilizando *prints* y entradas manuales de datos, lo que permitió detectar posibles inconsistencias de forma temprana.

En el futuro, estas pruebas informales serán reemplazadas por un conjunto de pruebas automatizadas más exhaustivas que cubrirán diversos escenarios y situaciones del sistema para garantizar su estabilidad y eficiencia en producción.

