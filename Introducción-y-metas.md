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
