<script>
export default {
    name: 'UserTable',
    data() {
        return {
            usuarios: [
                {
                    id: 1,
                    nombre: 'Gonzalo',
                    apellido: 'Román',
                    fechaNacimiento: '06-03-1989',
                    edad: 36
                },
                 {
                    id: 2,
                    nombre: 'Javier',
                    apellido: 'Reyes',
                    fechaNacimiento: '14-06-1991',
                    edad: 34
                },
                 {
                    id: 3,
                    nombre: 'Fernando',
                    apellido: 'Romero',
                    fechaNacimiento: '29-03-1990',
                    edad: 35
                },
            ]
        }
    },
    methods: {
      getRowClass(index) {
        if (index === 0) {
          return 'table-primary'; // Fila 1 con color primario
        } else if (index === 1) {
          return 'table-success'; // Fila 2 con color de éxito
        }
        return ''; // El resto de filas con el estilo predeterminado (striped)
      }
    }

}
</script>

<template>
  <div class="container mt-5">
    <h2 class="text-center mb-4">Lista de Usuarios</h2>
    <table class="table table-striped table-hover shadow-sm">
      <thead class="table-dark">
        <tr>
          <th scope="col">#</th>
          <th scope="col">Nombre</th>
          <th scope="col">Apellido</th>
          <th scope="col">Fecha de Nacimiento</th>
          <th scope="col">Edad</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="(u, idx) in usuarios" :key="u.id" :class="getRowClass(idx)">
          <td scope="row">{{idx + 1}}</td>
          <td>{{ u.nombre }}</td>
          <td>{{ u.apellido }}</td>
          <td>{{ u.fechaNacimiento }}</td>
          <td>{{ u.edad }}</td>
        </tr>
      </tbody>
    </table>
  </div>
</template>

<style>
/* Estilos adicionales para un mejor diseño */
.table {
  border-radius: 8px;
  overflow: hidden; /* Oculta el overflow para bordes redondeados */
}
.shadow-sm {
  box-shadow: 0 0.125rem 0.25rem rgba(0, 0, 0, 0.075);
}
</style>