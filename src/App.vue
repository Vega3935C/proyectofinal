



<script setup>
import { ref } from 'vue'
import LoginForm from './components/LoginForm.vue'
import PerfilUsuario from './components/PerfilUsuario.vue'
import ListaItems from './components/ListaItems.vue'
import DetalleItem from './components/DetalleItem.vue'
import FormularioItem from './components/FormularioItem.vue'
import { enLinea } from './services/conexion.js'

const token = ref(localStorage.getItem('token'))
const itemSeleccionado = ref(null)
const mostrarFormulario = ref(false)
const itemEditando = ref(null)
const recargarPerfil = ref(0)

function alIniciarSesion(nuevoToken) {
  token.value = nuevoToken
}

async function alCerrarSesion() {
  localStorage.removeItem('token')
  token.value = null
  itemSeleccionado.value = null
  cerrarFormulario()

  // Borrar el caché de la API al cerrar sesión
  await caches.delete('api-rubrika')
}

function verDetalle(id) {
  itemSeleccionado.value = id
}

function volverALista() {
  itemSeleccionado.value = null
}

function nuevoItem() {
  itemEditando.value = null
  mostrarFormulario.value = true
}

function editarItem(item) {
  itemEditando.value = item
  mostrarFormulario.value = true
}

function cerrarFormulario() {
  mostrarFormulario.value = false
  itemEditando.value = null
}

function alGuardar() {
  cerrarFormulario()
  recargarPerfil.value++
}

function alEliminar() {
  recargarPerfil.value++
}
</script>

<template>
  <div v-if="!enLinea" class="aviso-offline">
    Estás sin conexión. Mostrando datos guardados.
  </div>

  <template v-if="token">
    <PerfilUsuario
      :key="recargarPerfil"
      @sesion-cerrada="alCerrarSesion"
    />

    <FormularioItem
      v-if="mostrarFormulario"
      :item="itemEditando"
      @guardado="alGuardar"
      @cancelar="cerrarFormulario"
    />

    <DetalleItem
      v-else-if="itemSeleccionado"
      :id="itemSeleccionado"
      @volver="volverALista"
    />

    <ListaItems
      v-else
      @ver-detalle="verDetalle"
      @nuevo="nuevoItem"
      @editar="editarItem"
      @eliminado="alEliminar"
    />
  </template>

  <LoginForm v-else @sesion-iniciada="alIniciarSesion" />
</template>

<style>
.aviso-offline {
  background-color: #fff3cd;
  color: #856404;
  padding: 12px;
  text-align: center;
  border: 1px solid #ffeeba;
  margin-bottom: 10px;
}
</style>


