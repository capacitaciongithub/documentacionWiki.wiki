# Normas de desarrollo de código fuente

## 1. Distribución de Directorios Dentro de Proyecto Impo Comex VI

A continuación se muestra la distribución, del directorio del proyecto Impo Comex VI, considerando como proyecto base a ANP Framework:

## 2. Identificación de ventana principal en cada Directorio

Para identificar la ventana principal que se encuentra en cada uno de los directorios (carpetas) del Proyecto Impo Comex VI, es que se les debe asignar el siguiente nombre: principal.aspx

# Normas de desarrollo de base de datos

## 1. Identificador

Cada tabla debe tener un identificador interno, el cual es un campo de tipo int, es de auto incremento (de 1 en 1), generado de forma dinámica por la base de datos. Su valor inicial es 1. El nombre de dicho campo debe ser id_interno.

## 2. Nombre

El nombre de las tablas creadas en las bases de datos del proyecto Framework, deben anteponer el texto “fw_”.