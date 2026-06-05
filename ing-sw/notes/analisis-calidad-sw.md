<h1 style="font-size: 35px; color:#FFEAC5">Etapa de Analisis</h1>
>**Clase Teorica**: 12-05-2026
## Definicion (informal)

Es la etapa intermediaria entre la especificacion de requerimientos y el diseno del sistema, que permite la construccion del sw. La idea es poder comprender su dominio y definir correctamente las funcionalidades que tendra el mismo.

## 1. Modelo de Analisis

El modelo de analisis y la especificacion de requerimientos, permiten al desarrollador y al cliente evaluar la calidad del sw. Los modelos brindan al disenador de sw, la informacion necesaria de: la arquitectura, la interfaz, etc.

El modelo de analisis hace enfasis en responder "**Que**, no en el Como", que funciones, comportamiento tiene el sistema, como el usuario interactua con esto y bajo que interfaces.

>El Modelo de analisis posee 3 Objetivos:
1. Describir "**que requiere el cliente**".
2. Establecer las **bases** para la **creacion** de un **diseno de sw**.
3. Definir un conjunto de requerimientos que puedan validarse una vez construido el sw.

Por mas de entenderse como un puente entre la descripcion del sistema y el diseno del sistema, es **imposible** una **division clara o explicita**, entre las **tareas de analisis y de diseno**. Suele ocurrir que se haga:
- algo de diseno se hace como parte de analisis.
- algo de analisis se lleva a cabo dentro del diseno.

#### 1.1 Analisis de Dominio

Es la identificacion, analisis y especificacion de los requerimientos comunes, a partir de un dominio especifico de aplicacion, puede ser usado en multiples proyectos. Por ejemplo:
- **Dominio de un e-commerce**: Amazon, Mercado Libre, Temu (son distintos sistemas, pero poseen requerimientos comunes)

Un **analista de dominio**, "descubre y define":
1. patrones de analisis
2. clases de analisis
3. infromacion relacionada.

![[analisis-dominio.png|631]]
#### 1.2 Enfoques del Analisis

El enfoque puede ser un, analisis **estructurado** o un analisis **orientado a objetos**.

---
# Clase Practica - 14-05-2026
>**Trabajo Practico N3** 

## Estudio de Factibilidad

#### Impacto
Esta dependera de varios puntos:
- **Restricciones**: operativas, tecnologicas, legales (por ej. conexion con ARCA para la implementacion de facturas).
- Situacion actual.
- Tareas manuales.
- Existencia de sistemas actuales: por ejemplo, si se usa un sistema generico, como el ABC (para control de stock), entre otros.
- Tecnologia instalada: equipos electronicos, informaticos (computadoras, impresoras, maquinas etc.).
- Existencia de sucursales.
- Forma de trabajo.
- Comunicacion (internet, correo, etc.).

>En caso de no cumplirse o no existir uno de los incisos, directamente se omiten (no se colocan). 

#### Resistencia al cambio

```
      /\   
     /  \ -> No quiere -> Motivacion, muestra de beneficios 
    /----\
   /      \ -> No puede -> Se realizan capacitaciones
  /--------\
 /          \ -> No sabe -> Se le imparte conocimiento
 ------------
```
En caso de ser negativa, se realiza de a cuerdo a la decision del cliente, un plan de capacitacion (manuales, curso, etc.).

---
<h1 style="font-size: 35px; color:#FFEAC5">Calidad del SW</h1>
La calidad del sw, surgue de las industrias y organizaciones manofactureras, y la medicion de calidad se hace a traves del usuario final, si supera o no un umbral de aceptabilidad, usabilidad. Esto no ocurre con el software, pues, funciona o no funciona.

## Gestion de Calidad

#### A nivel de organizacion
La idea es estableer un marco para gestionar todo el proceso a traves de unos estandares definidos, esto conduce a obtener sw de buena calidad. 
#### A nivel de proyecto
...

### QA & QC

El **aseguramiento de calidad (QA)**, es la definicion de procesos y estandares para la obtencion de procutos de calidad y el **control de calidad (QC)**, es la aplicacion de esos procesos de calidad y su respectivo monitoreo y control.
#### QA

Este proceso se realiza incluso antes del desarrollo del mismo sw, gralmente puede ser en la etapa de diseno, pues ahi definiremos que es lo que vamos a controlar, se elabora un **plan de calidad** de acuerdo a los estandares de la org. Este **plan de calidad** describe cuales son las cualidades deseadas del sw, y como se mediran o valoraran.

>El **equipo de QA** debe ser **independiente** del **equipo de Desarrollo**, pues se necesita una perspectiva **objetiva**.

Estrutura suguerida

```
Introduccion del  ->  Planes del  ->  Descripciones  ->  Metas de  ->  Riesgos
Producto              Producto        de Proceso         Calidad
```

La idea es tener un documento de calidad, que describa las implementaciones y comprobaciones realizadas (pruebas de unidad, de integracion).

## Calidad del Software

La calidad del sw, se relaciona directamente con la calidad del desarrollo del mismo, aunque igual sigue siendo un punto complejo, pues el sw no se manufactura, se disena, es un proceso creativo/artesanal. Y como todo proceso artesanal, esta sujeto a las habilidades de las personas.

Desarrollar y asegurar el proceso, no asegura un producto de buena calidad, pero si me acerca a ello.

---
# Clase Practica - 04/06/2026

>Trabajo Practico N5 - Calidad de SW

La redaccion de requerimientos funcionales y no funcionales, evaluar la estandarizacion utilizada y mencionarla.

### Consigna 3

