<script setup lang="ts">
import { computed, ref, useId } from 'vue'
import { ESTADOS, ETIQUETA_ESTADO } from '../dominio/estados'
import { fechaChile } from '../dominio/tiempo'
import type { EstadoVuelo, ResumenVuelo } from '../tipos'
import TarjetaVuelo from './TarjetaVuelo.vue'

const props = defineProps<{ vuelos: ResumenVuelo[]; seleccionado: number | null }>()
const emit = defineEmits<{ seleccionar: [vueloId: number] }>()

type Orden = 'salida' | 'actualizacion' | 'codigo'

const ORDENES: { valor: Orden; etiqueta: string }[] = [
  { valor: 'salida', etiqueta: 'Salida más próxima' },
  { valor: 'actualizacion', etiqueta: 'Actualización más reciente' },
  { valor: 'codigo', etiqueta: 'Código de vuelo' },
]

// Las fechas del backend ("YYYY-MM-DDTHH:mm:ss", hora de Chile) se ordenan bien como texto.
// Primero las salidas por venir, de la más cercana a la más lejana; después las pasadas, de la más reciente.
function porSalida(a: ResumenVuelo, b: ResumenVuelo): number {
  const ahora = fechaChile(new Date())
  const aPasada = a.salidaProgramada < ahora
  const bPasada = b.salidaProgramada < ahora
  if (aPasada !== bPasada) return aPasada ? 1 : -1
  const orden = a.salidaProgramada.localeCompare(b.salidaProgramada)
  return aPasada ? -orden : orden
}

const COMPARAR: Record<Orden, (a: ResumenVuelo, b: ResumenVuelo) => number> = {
  salida: porSalida,
  actualizacion: (a, b) => b.ultimaActualizacion.localeCompare(a.ultimaActualizacion),
  codigo: (a, b) => a.codigoVuelo.localeCompare(b.codigoVuelo, 'es', { numeric: true }),
}

const idOrden = useId()
const filtro = ref<EstadoVuelo | null>(null)
const orden = ref<Orden>('salida')

const conteo = computed(() => {
  const total = new Map<EstadoVuelo, number>()
  for (const v of props.vuelos) total.set(v.estadoActual, (total.get(v.estadoActual) ?? 0) + 1)
  return total
})

// Solo los estados presentes, más el elegido para que no desaparezca al quedar en cero.
const opciones = computed(() =>
  ESTADOS.filter((e) => conteo.value.has(e) || e === filtro.value).map((e) => ({
    estado: e,
    etiqueta: ETIQUETA_ESTADO[e],
    cantidad: conteo.value.get(e) ?? 0,
  })),
)

const visibles = computed(() =>
  props.vuelos.filter((v) => !filtro.value || v.estadoActual === filtro.value).sort(COMPARAR[orden.value]),
)
</script>

<template>
  <section class="lista" aria-label="Lista de vuelos">
    <div class="lista__orden">
      <label :for="idOrden">Ordenar por</label>
      <select :id="idOrden" v-model="orden">
        <option v-for="o in ORDENES" :key="o.valor" :value="o.valor">{{ o.etiqueta }}</option>
      </select>
    </div>

    <div class="lista__filtros" role="group" aria-label="Filtrar por estado">
      <button type="button" class="lista__chip" :aria-pressed="filtro === null" @click="filtro = null">
        Todos <span>{{ vuelos.length }}</span>
      </button>
      <button
        v-for="o in opciones"
        :key="o.estado"
        type="button"
        class="lista__chip"
        :aria-pressed="filtro === o.estado"
        @click="filtro = o.estado"
      >
        {{ o.etiqueta }} <span>{{ o.cantidad }}</span>
      </button>
    </div>

    <p v-if="!vuelos.length" class="lista__vacio">No hay vuelos para mostrar.</p>
    <p v-else-if="!visibles.length" class="lista__vacio">
      No hay vuelos en estado {{ ETIQUETA_ESTADO[filtro!].toLowerCase() }}.
      <button type="button" class="lista__enlace" @click="filtro = null">Ver todos</button>
    </p>

    <ul v-else class="lista__vuelos">
      <li v-for="v in visibles" :key="v.vueloId">
        <button
          type="button"
          class="lista__vuelo"
          :aria-pressed="v.vueloId === seleccionado"
          @click="emit('seleccionar', v.vueloId)"
        >
          <TarjetaVuelo :vuelo="v" :activo="v.vueloId === seleccionado" />
        </button>
      </li>
    </ul>
  </section>
</template>

<style scoped>
.lista {
  display: grid;
  gap: 0.75rem;
}
.lista__orden {
  display: flex;
  align-items: center;
  justify-content: flex-end;
  gap: 0.5rem;
  font-size: 0.8rem;
  color: #64748b;
}
.lista__orden select {
  border: 1px solid #d0d9e6;
  border-radius: 6px;
  padding: 0.2rem 0.4rem;
  background: #fff;
  color: #0b2c5f;
  font: inherit;
  font-weight: 600;
}
.lista__filtros {
  display: flex;
  flex-wrap: wrap;
  gap: 0.4rem;
}
.lista__chip {
  display: inline-flex;
  align-items: center;
  gap: 0.35rem;
  border: 1px solid #d0d9e6;
  border-radius: 999px;
  padding: 0.25rem 0.7rem;
  background: #fff;
  color: #334155;
  font: inherit;
  font-size: 0.8rem;
  font-weight: 600;
  cursor: pointer;
}
.lista__chip span {
  border-radius: 999px;
  padding: 0 0.4rem;
  background: #eef2f7;
  font-size: 0.75rem;
}
.lista__chip[aria-pressed='true'] {
  border-color: #0f2744;
  background: #0f2744;
  color: #fff;
}
.lista__chip[aria-pressed='true'] span {
  background: #33496a;
}
.lista__vacio {
  margin: 0;
  color: #64748b;
}
.lista__enlace {
  border: 0;
  padding: 0;
  background: none;
  color: #005ce6;
  font: inherit;
  font-weight: 600;
  text-decoration: underline;
  cursor: pointer;
}
.lista__vuelos {
  display: grid;
  gap: 0.75rem;
  margin: 0;
  padding: 0;
  list-style: none;
}
.lista__vuelo {
  display: block;
  width: 100%;
  border: 0;
  border-radius: 10px;
  padding: 0;
  background: none;
  font: inherit;
  cursor: pointer;
}
.lista__vuelo:focus-visible {
  outline: 2px solid #005ce6;
  outline-offset: 2px;
}
.lista__vuelo:hover :deep(.tarjeta) {
  border-color: #bccdf5;
}
</style>
