<script setup lang="ts">
import { computed, ref, useId, watch } from 'vue'
import { ruta } from '../dominio/aeropuertos'
import { ESTADOS, ETIQUETA_ESTADO } from '../dominio/estados'
import { formatearDia, formatearHora, haceCuanto } from '../dominio/tiempo'
import type { EstadoVuelo, ResumenVuelo } from '../tipos'
import EstadoBadge from './EstadoBadge.vue'

const props = defineProps<{ vuelos: ResumenVuelo[]; fecha: string; estado: EstadoVuelo | null; cargando: boolean }>()
const emit = defineEmits<{
  'update:fecha': [fecha: string]
  'update:estado': [estado: EstadoVuelo | null]
  refrescar: []
  actualizar: [vueloId: number]
  verHistorial: [vueloId: number]
}>()

const idFecha = useId()
const idEstado = useId()

// Si se borra el campo, vuelve a la fecha vigente en vez de consultar un día vacío.
function cambiarFecha(campo: HTMLInputElement) {
  if (campo.value) emit('update:fecha', campo.value)
  else campo.value = props.fecha
}

function cambiarEstado(valor: string) {
  emit('update:estado', valor ? (valor as EstadoVuelo) : null)
}

const filas = computed(() =>
  [...props.vuelos]
    .sort((a, b) => a.salidaProgramada.localeCompare(b.salidaProgramada))
    .map((v) => ({
      vuelo: v,
      ruta: ruta(v.origenIata, v.destinoIata),
      salida: formatearHora(v.salidaProgramada, v.origenIata),
      dia: formatearDia(v.salidaProgramada, v.origenIata),
      retraso: v.estadoActual === 'RETRASADO' && v.retrasoMinutos > 0 ? `+${v.retrasoMinutos} min` : '',
      hora: formatearHora(v.ultimaActualizacion),
      hace: haceCuanto(v.ultimaActualizacion),
    })),
)

const TAMANOS = [5, 10, 25, 50]
const idTamano = useId()
const tamano = ref(10)
const pagina = ref(1)

const totalPaginas = computed(() => Math.max(1, Math.ceil(filas.value.length / tamano.value)))
const desde = computed(() => (pagina.value - 1) * tamano.value)
const filasPagina = computed(() => filas.value.slice(desde.value, desde.value + tamano.value))
const rango = computed(() => {
  const total = filas.value.length
  if (!total) return 'Sin vuelos'
  return `Mostrando ${desde.value + 1} a ${Math.min(desde.value + tamano.value, total)} de ${total} vuelos`
})

// Punto y coma y BOM para que Excel en español separe columnas y lea los acentos.
function celda(valor: string | number): string {
  let texto = String(valor)
  // Evita que una hoja de cálculo interprete el texto como fórmula.
  if (/^[=+\-@]/.test(texto)) texto = `'${texto}`
  return /[";\n]/.test(texto) ? `"${texto.replace(/"/g, '""')}"` : texto
}

function exportarCsv() {
  const encabezado = ['Vuelo', 'Origen', 'Destino', 'Salida programada (hora de Chile)', 'Estado', 'Retraso (min)', 'Última actualización (hora de Chile)']
  const lineas = filas.value.map(({ vuelo: v }) =>
    [
      v.codigoVuelo,
      v.origenIata,
      v.destinoIata,
      v.salidaProgramada.replace('T', ' '),
      ETIQUETA_ESTADO[v.estadoActual],
      v.retrasoMinutos,
      v.ultimaActualizacion.replace('T', ' '),
    ]
      .map(celda)
      .join(';'),
  )
  const contenido = `﻿${[encabezado.map(celda).join(';'), ...lineas].join('\r\n')}`
  const url = URL.createObjectURL(new Blob([contenido], { type: 'text/csv;charset=utf-8' }))
  const enlace = document.createElement('a')
  enlace.href = url
  enlace.download = `tablero-${props.fecha}${props.estado ? `-${props.estado.toLowerCase()}` : ''}.csv`
  enlace.click()
  URL.revokeObjectURL(url)
}

// Con otra fecha, otro estado u otro tamaño se vuelve a la primera página.
watch([() => props.fecha, () => props.estado, tamano], () => (pagina.value = 1))
// Si un refresco trae menos vuelos, la página no queda fuera de rango.
watch(totalPaginas, (total) => (pagina.value = Math.min(pagina.value, total)))
</script>

<template>
  <section class="tabla" aria-labelledby="tabla-titulo">
    <header class="tabla__cabecera">
      <div>
        <h2 id="tabla-titulo">Tablero de operaciones</h2>
        <p>Estado de los vuelos del día en tiempo real.</p>
      </div>
      <div class="tabla__herramientas">
        <button type="button" class="tabla__boton tabla__boton--secundario" :disabled="!filas.length" @click="exportarCsv">
          Exportar CSV
        </button>
        <button type="button" class="tabla__boton tabla__boton--secundario" :disabled="cargando" @click="emit('refrescar')">
          {{ cargando ? 'Actualizando…' : 'Refrescar' }}
        </button>
      </div>
    </header>

    <div class="tabla__filtros">
      <div class="tabla__campo">
        <label :for="idFecha">Fecha operacional</label>
        <input
          :id="idFecha"
          type="date"
          :value="fecha"
          @change="cambiarFecha($event.target as HTMLInputElement)"
        />
      </div>
      <div class="tabla__campo">
        <label :for="idEstado">Estado operativo</label>
        <select :id="idEstado" :value="estado ?? ''" @change="cambiarEstado(($event.target as HTMLSelectElement).value)">
          <option value="">Todos</option>
          <option v-for="e in ESTADOS" :key="e" :value="e">{{ ETIQUETA_ESTADO[e] }}</option>
        </select>
      </div>
    </div>

    <div class="tabla__marco">
      <table>
        <thead>
          <tr>
            <th scope="col">Vuelo</th>
            <th scope="col">Ruta</th>
            <th scope="col">Salida programada</th>
            <th scope="col">Estado operativo</th>
            <th scope="col">Última actualización</th>
            <th scope="col"><span class="tabla__solo-lector">Acciones</span></th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="f in filasPagina" :key="f.vuelo.vueloId">
            <th scope="row" class="tabla__codigo">{{ f.vuelo.codigoVuelo }}</th>
            <td>
              <strong>{{ f.vuelo.origenIata }} → {{ f.vuelo.destinoIata }}</strong>
              <span class="tabla__secundario">{{ f.ruta }}</span>
            </td>
            <td>
              <strong :class="{ 'tabla__tachado': f.vuelo.estadoActual === 'CANCELADO' }">{{ f.salida }}</strong>
              <span class="tabla__secundario">{{ f.dia }}, hora local</span>
              <span v-if="f.retraso" class="tabla__retraso">{{ f.retraso }}</span>
            </td>
            <td><EstadoBadge :estado="f.vuelo.estadoActual" /></td>
            <td>
              {{ f.hora }}
              <span class="tabla__secundario">{{ f.hace }}</span>
            </td>
            <td class="tabla__acciones">
              <button type="button" class="tabla__boton" @click="emit('actualizar', f.vuelo.vueloId)">
                Actualizar<span class="tabla__solo-lector"> {{ f.vuelo.codigoVuelo }}</span>
              </button>
              <button type="button" class="tabla__boton tabla__boton--secundario" @click="emit('verHistorial', f.vuelo.vueloId)">
                Historial<span class="tabla__solo-lector"> de {{ f.vuelo.codigoVuelo }}</span>
              </button>
            </td>
          </tr>
        </tbody>
      </table>
      <p v-if="!cargando && !filas.length" class="tabla__vacio">No hay vuelos para mostrar.</p>
      <p v-if="cargando" class="tabla__vacio" role="status">Cargando vuelos…</p>
    </div>

    <nav class="tabla__paginacion" aria-label="Paginación de vuelos">
      <p role="status">{{ rango }}</p>
      <div class="tabla__tamano">
        <label :for="idTamano">Vuelos por página</label>
        <select :id="idTamano" v-model.number="tamano">
          <option v-for="t in TAMANOS" :key="t" :value="t">{{ t }}</option>
        </select>
      </div>
      <div class="tabla__paginas">
        <button type="button" class="tabla__pagina" :disabled="pagina <= 1" @click="pagina--">
          Anterior
        </button>
        <span>Página {{ pagina }} de {{ totalPaginas }}</span>
        <button type="button" class="tabla__pagina" :disabled="pagina >= totalPaginas" @click="pagina++">
          Siguiente
        </button>
      </div>
    </nav>
  </section>
</template>

<style scoped>
.tabla {
  display: grid;
  gap: 1rem;
  border: 1px solid #dbe3ee;
  border-radius: 12px;
  padding: 1.25rem;
  background: #fff;
}
.tabla__cabecera {
  display: flex;
  flex-wrap: wrap;
  align-items: flex-start;
  justify-content: space-between;
  gap: 0.75rem 1rem;
}
.tabla__cabecera h2 {
  margin: 0;
  font-size: 1.2rem;
  color: #0b2c5f;
}
.tabla__cabecera p {
  margin: 0.2rem 0 0;
  font-size: 0.85rem;
  color: #64748b;
}
.tabla__herramientas {
  display: flex;
  gap: 0.4rem;
}
.tabla__filtros {
  display: flex;
  flex-wrap: wrap;
  gap: 0.75rem 1rem;
  border-radius: 8px;
  padding: 0.75rem 1rem;
  background: #eff4ff;
}
.tabla__campo {
  display: grid;
  gap: 0.3rem;
  min-width: 12rem;
}
.tabla__campo label {
  font-size: 0.7rem;
  font-weight: 700;
  text-transform: uppercase;
  color: #475569;
}
.tabla__campo input,
.tabla__campo select {
  height: 2.2rem;
  border: 1px solid #d9d9d9;
  border-radius: 6px;
  padding: 0 0.5rem;
  background: #fff;
  font: inherit;
}
.tabla__marco {
  overflow-x: auto;
}
table {
  width: 100%;
  border-collapse: collapse;
  font-size: 0.875rem;
}
th,
td {
  border-bottom: 1px solid #edf1f7;
  padding: 0.65rem 0.75rem;
  text-align: left;
  vertical-align: middle;
}
thead th {
  border-bottom-color: #dbe3ee;
  font-size: 0.7rem;
  font-weight: 700;
  text-transform: uppercase;
  white-space: nowrap;
  color: #64748b;
}
tbody tr:hover {
  background: #f8fafc;
}
td strong {
  color: #0b2c5f;
}
.tabla__codigo {
  font-weight: 700;
  white-space: nowrap;
  color: #005ce6;
}
.tabla__secundario {
  display: block;
  font-size: 0.75rem;
  color: #64748b;
}
.tabla__retraso {
  display: block;
  font-size: 0.75rem;
  font-weight: 600;
  color: #8a5200;
}
.tabla__tachado {
  text-decoration: line-through;
  color: #a12727 !important;
}
.tabla__acciones {
  white-space: nowrap;
  text-align: right;
}
.tabla__boton {
  border: 1px solid #005ce6;
  border-radius: 6px;
  padding: 0.3rem 0.75rem;
  background: #005ce6;
  color: #fff;
  font: inherit;
  font-size: 0.8rem;
  font-weight: 600;
  cursor: pointer;
}
.tabla__boton + .tabla__boton {
  margin-left: 0.4rem;
}
.tabla__boton--secundario {
  border-color: #94a3b8;
  background: #fff;
  color: #0b2c5f;
}
.tabla__boton:disabled {
  opacity: 0.7;
  cursor: progress;
}
.tabla__paginacion {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: space-between;
  gap: 0.75rem 1.5rem;
  font-size: 0.85rem;
  color: #475569;
}
.tabla__paginacion p {
  margin: 0;
}
.tabla__tamano,
.tabla__paginas {
  display: flex;
  align-items: center;
  gap: 0.5rem;
}
.tabla__tamano select {
  border: 1px solid #d0d9e6;
  border-radius: 6px;
  padding: 0.2rem 0.4rem;
  background: #fff;
  font: inherit;
}
.tabla__pagina {
  border: 1px solid #d0d9e6;
  border-radius: 6px;
  padding: 0.3rem 0.75rem;
  background: #fff;
  color: #0b2c5f;
  font: inherit;
  font-weight: 600;
  cursor: pointer;
}
.tabla__pagina:disabled {
  color: #94a3b8;
  cursor: not-allowed;
}
.tabla__vacio {
  margin: 0;
  padding: 1rem 0.75rem;
  color: #64748b;
}
.tabla__solo-lector {
  position: absolute;
  width: 1px;
  height: 1px;
  overflow: hidden;
  clip-path: inset(50%);
  white-space: nowrap;
}
</style>
