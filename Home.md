# Prueba Mercado Libre

Wiki con la documentación de arquitectura de la prueba para Mercadolibre, desarrollador backend.

# Introducción y metas

<!-- Short description of the requirements, driving forces, extract (or abstract) of requirements. Top three (max five) quality goals for the architecture which have highest priority for the major stakeholders. A table of important stakeholders with their expectation regarding architecture.-->

Bienvenido a la wiki del examen Mercado Libre para desarrollador backend desarrollado por Wilian Pantoja, aquí encontrará todo lo relacionado al desarrollo de la prueba.

Se requiere un programa con un método que permita detectar si un humano es mutanto basándose en su secuencia de ADN. 

## Características principales

A continuación se listan las funcionalidades desarrolladas en la prueba [Examen Mercadolibre  - Mutantes.pdf](https://github.com/wfpc92/prueba-meli/files/8127596/Examen.Mercadolibre.-.Mutantes.pdf):

* Procesar una lista de caracteres que representan la secuencia de ADN de un humano, cada elemento de la lista representa una fila de una tabla de dimensiones NxN. Los caracteres solo se encuentran dentro del conjunto `{'A', 'T', 'C', 'G'}`. Dado que se presente mas de una secuencia de cuatro letras iguales de forma oblicua, horizontal o vertical, se detecta como un mutante.
* Generar estadísticas de las verificaciones de ADN, con la siguiente información recolectada: número de mutantes, número de humanos y ratio.

## Metas de calidad

Se identifican los atributos de calidad con mayor prioridad para los interesados en el proyecto.

### Malla de atributos de calidad

| Número | Atributo | Descripción |
|--------|----------|-------------|
| 1 | Performance| El sistema debe permitir recibir fluctuaciones agresivas de tráfico (entre 100 y 1 millón de peticiones por segundo) |
| 2 | Testeabilidad | El sistema debe permitir se testeable, y garantizar una cobertura de código mayor al 80% del sistema en ejecución |

---
**Nota:**

La lista de atributos de calidad no están documentados en esta wiki.

---

## Partes interesadas (Stakeholders)

| Influencia | Nombre | Descripción |
|------------|--------|-------------|
| Alto | Fernando Mendieta Alvarado| Talent Acquisition Sr. Analyst - IT Business, Mercadolibre|
| Alto | Wilian Fernando Pantoja Carvajal | Aspirante a desarrollador backend Mercadolibre |

# Restricciones de la arquitectura

<!-- Anything that constrains teams in design and implementation decisions or decision about related processes. Can sometimes go beyond individual systems and are valid for whole organizations and companies.-->

## Restricciones técnicas
|  | Restricción | Motivación |
|--|-------------|------------|
| TC1 | El programa puede ser desarrollado en cualquiera de estos lenguajes: Java / Golang / C-C++ / Javascript (node) / Python / Ruby |
| TC2 | Se solicita exponer un API publico, por lo que se utilizará un servicio gratuito para exponerla. |

## Restricciones Organizacionales
|  | Restricción | Motivación |
|--|-------------|------------|
| OC1 | Contexto del desarrollo | el desarrollo del programa se realiza en el marco del proceso de selección de desarrollador backend para empresa Mercadolibre |
| OC2 | Calendario | Empezando el 21 de febrero de 2022 (se envía prueba técnica por email) hasta el 27 de febrero de 2022. |
| OC3 | Configuración y control de versionamiento | [Repositorio de código fuente Prueba técnica](https://github.com/wfpc92/prueba-meli) |
| OC4 | Licencia de código | El desarrollo de esta aplicación es de carácter público y dirigido a la empresa Mercadolibre, sin embargo, una vez se entreguen los resultados de la prueba, se elimininará el acceso público y quedará hospedado de forma privada en el repositorio, a menos que Mercadolibre solicite dejar acceso público. |

## Convenciones
|  | Convención | Motivación |
|--|------------|------------|
| C1 | Documentación de la arquitectura | La documentación de esta wiki está basada en la implementación descrita en el modelo español de arc42 y la diagramación según modelo C4 de diseño. |
| C3 | Convención mensajes commit para git | Para los mensajes de commit para repositorios se usará [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/). |
| C4 | Idioma | Todo lo relacionado con la codificación y documentación se escribirá en  **español.** |
| C5 | Métricas de calidad de código |  |
| C6 | Linter de codigo |  |

# Alcance y contexto del sistema

<!-- Delimits your system from its (external) communication partners (neighboring systems and users). Specifies the external interfaces. Shown from a business/domain perspective (always) or a technical perspective (optional)-->

## Contexto del sistema

Colocar diagrama de contexto 



| Interface de negocio | Canal |
|----------------------|-------|
| interfaces externas | API (https) |


## Backend 

servicio backend

** link al swagger del sistema

# Estrategia de la solución

<!--Summary of the fundamental decisions and solution strategies that shape the architecture. 
Can include technology, top-level decomposition, approaches to achieve top quality 
goals and relevant organizational decisions.-->

## Tecnología

tecnologia


## Descomposición de alto nivel

Para la implementación de la aplicación se ha decidido dividirlo en tres paquetes de clases y componentes:

* App: contiene la lógica de aplicación que presenta y recibe información necesaria para interactuar con los sistemas externos.
* Data: Obtiene los datos desde las fuentes de sistemas externos.
* Domain: Define las reglas de negocio descritas en las características principales.

Colocar diagrama c3

# Vista de bloques

<!--Static decomposition of the system, abstractions of source-code, shown as hierarchy of white boxes (containing black boxes), up to the appropriate level of detail.-->

vista de bloque

# Vista de ejecución

<!--Behavior of building blocks as scenarios, covering important use cases or features, interactions at critical external interfaces, operation and administration plus error and exception behavior.-->

vistra de ejecucion

# Vista de despliegue

<!--Technical infrastructure with environments, computers, processors, topologies. Mapping of (software) building blocks to infrastructure elements.-->

Vista de desplioeuge

# Conceptos transversales (Cross-cutting)

<!-- Overall, principal regulations and solution approaches relevant in multiple parts (→ cross-cutting) of the system. Concepts are often related to multiple building blocks. Include different topics like domain models, architecture patterns and -styles, rules for using specific technology and implementation rules. -->
## Persistencia

persistenaica

## Diseño gráfico e interfaz de usuario

Diseño 

## Manejo de sesión

No hay establecido actualmente un mecanismo de manejo de sesión desde el punto de vista de negocio ni de aplicación.

## Seguridad física

No se ha considerado algún aspecto de seguridad relevante para la salud del usuario.

## Comunicaciones e integración

Se usará protocolos de comunicación basados en https a través de internet, no se garantizará la consistencia de la funcionalidad si se rompe el hilo de la comunicación cuando se usa internet y este falla. Hay contemplado un tiempo timeout para las consultas a los servicios REST, no hay un mecanismo de reintentos implementado. Así mismo, la disponibilidad dependerá únicamente de la disponibilidad del servicio API Rest, en conjunto con la disponibilidad de internet del usuario.

## Manejo de excepción

Los manejos de excepción se darán implementados códigos genéricos de comunicación REST proporcionadas por la documentación del API Rest.

La excepciones no controladas no serán auditadas, sin embargo, la aplicaicón será amigable con el usuario dejándole saber que ha sucedido un fallo en la operación y reiniciando la actividad actual en la que se encontraba el usuario.

## Configuraciones

### Internacionalización

El idioma por defecto será español.

### Capacidad de pruebas

capacidad de pruebas

* auditoria
* cache
* configuración
* manejo de excepciones
* logs
* seguridad

# Riesgos y deuda técnica

<!-- Known technical risks or technical debt. What potential problems exist within or around the system? What does the development team feel miserable about? --> 

## Riesgos

* lista de riesgos

## Deuda técnica

El reporte de deuda técnica basado en las métricas de calidad de código se pueden obtener mediante el siguiente comando

`comando de java `


# Glosario

Glosario

# Contribución

Wilian Pantoja
