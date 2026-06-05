>**Clase Teorica**: 05-05-2026

<h1 style="font-size: 35px; color:#E03F4F">Ingenieria de Requerimientos</h1>
## Definicion

Proceso de captura de requerimientos, siguiendo un enfoque ingenieril, de manera formal, estrcuturada y organizada. Los **requerimientos** reflejan las necesidades de los clientes por un sistema que atienda cierto proposito. *"El proceso de descubrir, analizar, documentar y verificar (servicios y restricciones), se denomida ing. de requerimientos."*

Los **servicios** recaen en requisitos funcionales, mientras que las **restricciones**, en requisitos no funcionales.

### Niveles de descripciones de Requerimientos

Pueden ser, **del usuario**, enunciados en un lenguaje natural + diagramas, acerca de los servicios que espera. Son muy generales y se extiendes hacia varios otros requerimientos del sistema. Por otra parte pueden ser **del sistema**, las cuales son mas detalladas, forman parte del contrato del comprador y el cliente.

>En los del usuario, por lo gral. no estan interesados en la forma en la que se implementa el sistema, por otro lado los administradores si

### Tipos de Requerimientos (RF & RNF)

#### Funcionales
Enuncian los servicios que el sistema debe proveer, como reaccionar ante las entradas, en ocasiones tambien explican que no hace el sistema, responden al, **que se hara, o hace el sistema?**. Pueden variar desde generales y muy especificos, pero esta especificacion siempre debe ser **completa y consistente**.

**Dependen de:**
* El tipo de SW
* Los usuarios esperados
* Enfoque de la org.

#### No Funcionales
Son limitaciones sobre servicios o funciones, incluyen restricciones (temporizacion, proceso de desarrollo, estandares). Describen el, **como se hara?**. Afectan a la arquitectura global del sistema. Estos requerimientos siempre que sea posible deben ser escritos de forma **cuantitiva**, para que sean medibles (**metrica**: rapidez, tamano, facilidad de uso, fiabilidad, robustez, portabilidad, etc.).

**Surgen de:**
- Restricciones presupuestarias
- Politicas de la org.
- Necesidad de interoperabilidad 
	- **Por ejemplo**, un sistema de pago electronico, que necesite comunicarse con el sistema del banco, que verifique la veracidad y validez de la tarjeta, **esto debe ser rapido.**
- Factores externos (regulacion y legislacion)

>[!NOTE]
>"Ambos requerimientos no son faciles de determinar, pues no son independientes, generan o restringen otros requerimientos, un RNF puede generar un RF."

## Documento de Requerimientos

Llamado especificacion de requerimientos de sw (SRS), es un comunicado oficial, de lo que deben implementar los desarrolladores del sistema, incluye todos los requerimientos (del usuario y del sistema).

EL nivel de detalle de este documento depende de:
- Tipo del sistema
- Proceso de desarrollo

> Los Sistemas Criticos deben tener especificacion de requerimientos detallada, por seguridad y confiabilidad.

## Especificacion de requerimientos (como se escriben los req.)

Es el proceso de escribir un documento de requerimientos, no debe incluir detalles de la arquitectura o diseno. La idea es acompanar un lenguaje natural, con tablas, graficos/diagramas.

#### Especificacion estructurada
Se hace uso de plantillas, a diferencia del lenguaje natural, ahora es mas formal. Se representa de forma estructurada, sobre objetos, fucniones y eventos del sistema. Al utilizar esta especificacion, se reduce la ambiguedad del lenguaje.


## Proceso de Ingenieria de Requerimientos

La ing. de requerimietnos tiene un proceso, por lo cual tiene actividades. Se suele utilizar un modelo en espiral, con 3 etapas, **Adquisicion, Especificacion y Validacion**, en el inicio se realiza una especificacion de la empresa, un estudio de factibilidad, la adquisicion de requerimientos del usuario. Con el fin de obtener un documento de requerimientos.

Es un proceso iterativo donde las actividades estan entrelazadas, por lo que se hace enfasis en el inicio.

>Se puede utiliza el **desarrollo agil**, en ves de la creacion de prototipos, de manera que: se disen en concunjo, los requerimientos y la implementacion.

## Adquisicion y Analisis de Requerimientos

En esta actividad los Ing. de requerimientos **trabajan con los clientes y usuarios finales** del sistema para **descubrir**:
- Dominio de la app
- Servicios
- Desempeno
- Hardware requerido

#### Proceso

![[proceso-adquisicion-req.png|420]]

### 1. Descubrimiento de los Requisitos

Recopilar informacion sobre el sistema requerido y los existentes, asi "separar" los del usuario y del sistema. En este ambito suelen aparecer profesionales capacitados con habilidades especificas para capturar estos requerimientos.

> Los participantes varian desde administradores a usuarios finales.

Se utilizan entrevistas formales e informales en este punto, y normalmente se realiza una combinacion de ambas. 

