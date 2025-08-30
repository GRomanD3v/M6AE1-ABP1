# Ejercicio M6AE1 - ABP1 Introducción al Framework VueJS
### Autor: Gonzalo Román
### Repositorio:https://github.com/GRomanD3v/M6AE1-ABP1.git
---
# Aprendizaje esperado:
Describir los aspectos fundamentales de un framework orientado a
componentes para el desarrollo de una aplicación Front-End.

---
# Actividad
Para comenzar con nuestro aprendizaje de VueJS, vamos a realizar un
proyecto simple, vamos a instalar Vue cómo lo aprendimos en clase.

Este mini proyecto, consiste en mostrar una tabla de usuarios, en donde
deberás mostrar una tabla con los datos de tres (3) personas (pueden ser
datos ficticios), estos datos deben ser:
- Nombre.
- Apellido.
- Fecha de Nacimiento.
- Edad.
### Requerimientos
- Utiliza bootstrap para darle estilo a la tabla.
- Todos estos datos deben estar almacenados en la data de la
instancia de VueJS y ser renderizados en la tabla directamente.
- Si utilizas arreglos y objetos en las variables dentro de la `data` de la
instancia de Vue, serán menos líneas de programación.

---
### Cómo se Ejecuta el Código
1. index.html (Punto de Entrada): Este es el archivo principal. Cuando ejecutas npm run dev, Vite utiliza este HTML como plantilla. Aquí es donde se carga el CDN de Bootstrap en la sección <head>, asegurando que los estilos estén disponibles globalmente antes de que Vue se inicie. También, la línea <div id="app"></div> actúa como un contenedor para toda tu aplicación de Vue.

2. main.js (Inicialización de Vue): Este script es el corazón de tu aplicación. Importa el componente App y monta la instancia de Vue en el contenedor #app que está en index.html.

3. App.vue (Componente Principal): Este archivo sirve como el "esqueleto" de tu aplicación. Importa el componente UserTable y lo renderiza dentro de su template. Esto permite que tu aplicación sea modular, separando la lógica de la tabla en su propio archivo.

4. UserTable.vue (Lógica de la Tabla): Aquí es donde reside la funcionalidad clave.

- La sección ```<script>``` define el array de objetos usuarios dentro de data().

- La sección ```<template>``` utiliza la directiva v-for para iterar sobre el array usuarios. Por cada objeto en el array, se crea una nueva fila ```<tr>```.

- Dentro del bucle, los valores de cada objeto (como u.nombre, u.apellido, etc.) son insertados dinámicamente en las celdas de la tabla (```<td>```).

---
### Requisitos Cumplidos
EL proyecto se ejecuta correctamente y cumple con los tres requisitos principales:

- Utiliza Bootstrap para darle estilo a la tabla: ✅ Bootstrap a través de un CDN en el archivo index.html. Las clases como table-dark, table-striped, table-hover y table-primary aplican los estilos de la librería directamente en la tabla.

- Datos almacenados en la data de la instancia de Vue y renderizados directamente: ✅ El componente UserTable.vue tiene un array de objetos llamado usuarios dentro de la propiedad data(). Este array contiene toda la información de la tabla y es renderizado de manera dinámica utilizando la directiva v-for. Esto evita que tengamos que escribir cada fila manualmente en el HTML.

- Uso de arreglos y objetos para menos líneas de código: ✅ Al almacenar la información en un array de objetos, el código es más limpio y eficiente. En lugar de tener una línea de HTML por cada usuario, el bucle v-for itera sobre el array y genera automáticamente las filas necesarias, lo que reduce la cantidad de código y facilita la adición de nuevos usuarios en el futuro.
