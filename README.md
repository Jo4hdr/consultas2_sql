# Modelo fisico de la BD

![Modelo fisico](img/modelo_fisico.png "Modelo fisico")


## Estructura de Departamento

![Departamento](img/Departamento.png "Departamento")

## Estructura de Empleado

![Empleado ](img/Empleado.png "Empleado")


## Consultas de la base de datos.

1. Obtener la lista de los apellidos de todos los empleados.

`SELECT apellidos_empleado FROM Empleado;`

![consulta1](img/consulta1.png "consulta1")

2. Obtener los apellidos de todos los empleados sin repeticiones.

`SELECT DISTINCT apellidos_empleado FROM Empleado;`

![consulta2](img/consulta2.png "consulta2")

3. Obtener todos los datos de los empleados que se apellidan 'Gomez'.

`SELECT * FROM Empleado WHERE apellidos_empleado LIKE 'Gomez%';`

![consulta3](img/consulta3.png "consulta3")

4. Obtener todos los datos de los empleados que se apellidan "Diaz" y los que se apellidan "Rodriguez".  Usar OR o IN

`SELECT * FROM Empleado WHERE apellidos_empleado LIKE 'Diaz%' OR apellidos_empleado LIKE 'Rodriguez%';`

![consulta4](img/consulta4.png "consulta4")

5. Obtener los nombres de los empleados que trabajan en el departamento 11

`SELECT nombre_empleado FROM Empleado WHERE id_departamento = 11;`

![consulta5](img/consulta5.png "consulta5")

6. Obtener todos los datos de los empleados cuyo apellido empiece por 'P'

`SELECT * FROM Empleado WHERE apellidos_empleado LIKE 'P%';`

![consulta6](img/consulta6.png "consulta6")

7. Obtener el presupuesto total de todos los departamentos.

`SELECT SUM(presupuesto_departamento) AS total_presupuesto FROM Departamento;`

![consulta7](img/consulta7.png "consulta7")

8. Obtener el número de empleados de cada departamento.

`SELECT id_departamento, COUNT(*) AS cantidad_empleados FROM Empleado GROUP BY id_departamento;`

![consulta8](img/consulta8.png "consulta8")

9. Obtener un listado completo de empleados, incluyendo por cada empleado los datos del empleado y de su departamento.

`SELECT * FROM Empleado, Departamento WHERE Empleado.id_departamento = Departamento.id_departamento;`

![consulta9](img/consulta9.png "consulta9")

10. Obtener un listado completo de empleados, incluyendo el nombre y apellidos del empleado junto al nombre y presupuesto de su departamento.

`SELECT nombre_empleado,apellidos_empleado,nombre_departamento, presupuesto_departamento FROM Empleado, Departamento WHERE Empleado.id_departamento = Departamento.id_departamento;`

![consulta10](img/consulta10.png "consulta10")

11. Obtener los nombres y apellidos de los empleados que trabajen en departamentos cuyo presupuesto sea mayor a 100000000

`SELECT nombre_empleado, apellidos_empleado FROM Empleado WHERE id_departamento IN ( SELECT id_departamento FROM Departamento WHERE presupuesto_departamento > 100000000 );`

![consulta11](img/consulta11.png "consulta11")

## ¿Cómo funciona el INNER JOIN?
El INNER JOIN actúa como un puente que une estas dos tablas, pero solo cruza a los empleados que tienen un departamento asignado que existe en la tabla de departamentos.

Paso 1: El JOIN mira a cada empleado uno por uno.

Paso 2: Busca su id_departamento en la tabla de Departamentos.

Paso 3: Si encuentra una coincidencia (es decir, si el número de departamento del empleado existe en la lista de departamentos), une la información de ambas tablas para ese empleado.

El resultado final: "Solo los que coinciden"
La tabla de Resultado (a la derecha) muestra el resultado de la consulta SQL. Como puedes ver, solo aparecen los empleados cuyo departamento se encontró.

¿Qué pasó con Pedro? Pedro (id_empleado 3) no aparece en el resultado. ¿Por qué? Porque su código de departamento es "Ventas" y en la tabla de Departamentos, "Ventas" no existe. Como no hubo una coincidencia exacta, se quedó fuera de la lista final.

En resumen: El INNER JOIN te devuelve una lista combinada que solo contiene las filas donde el valor que estás comparando (en este caso, el id_departamento) existe en ambas tablas. ¡Es así de simple!

![Inner join](img/InnerJoin.png "InnerJoin")

## Guía de la Imagen: "Misión: Subconsultas en SQL"
Para explicar las subconsultas a jóvenes de 15 años, he utilizado la analogía de una "consulta dentro de otra consulta", como si fueran muñecas rusas o niveles de un videojuego.

El Desafío: "Encontrar los empleados que trabajan en departamentos con un presupuesto mayor a 3000".

Tablas Base (El Mapa estelar):

Tabla DEPARTAMENTO: Muestra los departamentos con sus IDs, nombres y presupuestos.

Tabla EMPLEADO: Muestra los empleados con sus IDs, nombres, apellidos y el ID del departamento al que pertenecen.

La Subconsulta (La Misión Interna):

Esta es la "consulta que se ejecuta primero". Está representada dentro de un círculo naranja.

Su objetivo es extraer solo los id_departamento de los departamentos que tienen un presupuesto > 3000.

Resultado de la Subconsulta: Una lista de IDs: [10, 30].

La Consulta Principal (La Misión Externa):

Esta es la consulta que usa el resultado de la subconsulta. Está representada en un círculo verde más grande.

Su objetivo es seleccionar los empleados cuyo id_departamento esté dentro de la lista que generó la subconsulta (10, 30).

Resultado Final:

La tabla verde a la derecha muestra el éxito de la misión: solo aparecen los empleados cuyo departamento cumplía la condición de presupuesto.

Código SQL Didáctico:

He incluido el código SQL real en la parte inferior, resaltando con colores la Consulta Externa y la Subconsulta (Interna) para que se entienda la estructura sintáctica.

![Inner join](img/Subconsulta.png "InnerJoin")


