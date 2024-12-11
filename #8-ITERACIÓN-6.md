# Iteración 6

## Funcionalidades

**Iteración 6**

- **Componente 4**

| Iteración | **Caso de Uso** | **Descripción**                       | Funcionalidades                                     |
| --------- | --------------- | ------------------------------------- | --------------------------------------------------- |
| **it6**   | **CDU.GC.01**   | Evaluar y generar informes de calidad | - **RFC13**<br />- **RFC14**<br />- **RFC15**<br /> |

- **Componente 6**

| Iteración | **Caso de Uso** | **Descripción**               | Requisitos                                          |
| --------- | --------------- | ----------------------------- | --------------------------------------------------- |
| **it6**   | **CDU.S.06**    | Generar mediciones de calidad | - **RFS13**<br />- **RFS14**<br />- **RFS15**<br /> |



## Diagrama de casos de uso

![image](https://github.com/user-attachments/assets/db41f039-1b23-4120-a9a6-a63020d8e8c7)

![image](https://github.com/user-attachments/assets/dc87a3c0-e3d4-4b86-bf71-244e67dab072)


## Requisitos

Se han analizado los requisitos funcionales que abarcan los casos de uso que se desarrollan en esta iteración, que son:

- **CDU.GC.01:** Evaluar y generar informes de calidad
  - **RFC13:** Realizar mediciones de calidad
  - **RFC14:** Realizar evaluaciones de calidad
  - **RFC15:** Generar informes de calidad
- **CDU.S.06:** Generar mediciones de calidad
  - **RFS13:** Procesar mediciones de calidad
  - **RFS14:** Procesar evaluación de calidad
  - **RFS15:** Almacenar informes de calidad

Y se han añadido como el flujo de eventos de cada caso de uso:

- **CDU.GC.01:**

![image](https://github.com/user-attachments/assets/3839f12f-0306-4bf1-8883-39f07574457f)

- **CDU.S.06:**	

![image](https://github.com/user-attachments/assets/26122cfb-853d-4352-9775-914ab79b7e85)

## Análisis

En esta iteración, el enfoque principal será la gestión de las mediciones, evaluaciones e informes de calidad, estableciendo clases relacionadas con estas funcionalidades en el Diagrama de Clases de Análisis. 

Se definen las siguientes clases y relaciones:

- **CDU.GC.01:**

  - **IUsuarioEvaluador:** Es una interfaz que define las acciones disponibles para los evaluadores responsables de realizar mediciones y evaluaciones de calidad, como gestionar parámetros y visualizar resultados.

  - **IMedicionCalidad:** Es una interfaz que permite al sistema interactuar con las funcionalidades de procesamiento y almacenamiento de datos relacionados con las mediciones.

  - **ControlCalidad:**
    Es una clase de control que gestiona las operaciones relacionadas con las mediciones, evaluaciones y generación de informes. Actúa como puente entre los evaluadores y las funcionalidades del sistema.

  - **MedicionCalidad:**
    Es una clase entidad que representa las mediciones realizadas, almacenando información como los parámetros evaluados, resultados y fecha de medición.

  - **InformeCalidad:**
    Es una clase entidad que genera y almacena los informes resultantes de las mediciones y evaluaciones, incluyendo detalles como métricas obtenidas, análisis y recomendaciones.

  - **ParametroCalidad:**
    Es una clase entidad que define los parámetros a evaluar, como eficiencia, usabilidad o seguridad, permitiendo configuraciones personalizadas para cada proyecto.

  - **Proyecto:**
    Es una clase entidad que, además de las funcionalidades previas, ahora incluye una relación con las mediciones e informes generados como parte de la evaluación de calidad.

![image](https://github.com/user-attachments/assets/d12a6e99-868f-41e3-8dbb-abb28f0088c9)

- **CDU.S.01:**

  - **ISistemaMDX:**
    Clase que actúa como la interfaz de comunicación entre los evaluadores de calidad y los componentes del sistema que gestionan mediciones y evaluaciones.
  - **ControlCalidad:**
    Es una clase de control que administra las operaciones relacionadas con la recolección de datos de calidad, la ejecución de evaluaciones y la generación de informes.
  - **RepositorioMediciones:**
    Es una clase que representa la conexión con el sistema de almacenamiento de datos, manejando las mediciones realizadas y asegurando su persistencia en la base de datos.
  - **GestorInformes:**
    Es una clase que administra la generación y exportación de informes de calidad, recopilando los resultados de evaluaciones y transformándolos en formatos utilizables por los interesados.

![image](https://github.com/user-attachments/assets/595e1f92-deb1-4014-987b-0a5f19cb9a82)

## Diseño

![image](https://github.com/user-attachments/assets/b95a5f7f-0573-4de0-b823-e88dfba02d7c)

![image](https://github.com/user-attachments/assets/dd80dbc7-de7f-4859-a537-114e584321ec)


## Implementación

En esta iteración, se desarrollan los casos de uso **CDU.GC.01** y **CDU.S.06**, orientados a evaluar y generar informes de calidad, así como realizar mediciones de calidad dentro del sistema. Estos casos de uso permiten gestionar y analizar la calidad mediante reportes y mediciones.

**Realizado el 4 de diciembre por Lucía**

---

**Planificación y Organización del Trabajo**

**División de Grupos**

| **Grupo de Trabajo** | **Funcionalidades**            | **Responsables** | **Issue de Trabajo** |
|----------------------|--------------------------------|------------------|----------------------|
| Grupo de trabajo 1    | RFC13, RFC14, RFC15, RFS13, RFS14, RFS15 | Lucía           | [#G1](https://github.com/AlejandroFernandezMunoz/ISO2-LAB-C03/issues/7) |

---

**Ramas de Trabajo**

- **Rama de Features:**
  - **CDU.GC.01:** Evaluar y generar informes de calidad  
    *(feature/CDU.GC.01)*  
    [Rama de Features - CDU.GC.01](https://github.com/AlejandroFernandezMunoz/ISO2-LAB-C03/tree/gc/feature/CDU.GC.01)
  - **CDU.S.06:** Generar mediciones de calidad  
    *(feature/CDU.S.06)*  
    [Rama de Features - CDU.S.06](https://github.com/AlejandroFernandezMunoz/ISO2-LAB-C03/tree/server/feature/CDU.S.06)

- **Rama de Desarrollo (Integración Final):**
  - **develop**  
    [Rama de Develop](https://github.com/AlejandroFernandezMunoz/ISO2-LAB-C03/tree/develop)

---

## Pruebas

Durante esta iteración, se realizaron pruebas iniciales para evaluar la correcta implementación de las funcionalidades relacionadas con la generación de informes y mediciones de calidad. Estas pruebas se centraron en verificar la precisión y fiabilidad de los datos generados, así como asegurar que el sistema cumpliera con los objetivos establecidos.

Aunque las pruebas realizadas fueron informales, los resultados obtenidos indicaron que las funcionalidades implementadas cumplen con los requisitos básicos. Se espera que, conforme avancen las iteraciones, se realicen pruebas más exhaustivas y formales para garantizar el rendimiento y la calidad del sistema a largo plazo.
