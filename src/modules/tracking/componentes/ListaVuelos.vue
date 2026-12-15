<script setup lang="ts">
import { computed, ref } from 'vue'
import { ESTADOS, ETIQUETA_ESTADO } from '../dominio/estados'
import type { EstadoVuelo, ResumenVuelo } from '../tipos'
import TarjetaVuelo from './TarjetaVuelo.vue'

const props = defineProps<{ vuelos: ResumenVuelo[]; seleccionado: number | null }>()
const emit = defineEmits<{ seleccionar: [vueloId: number] }>()

const filtro = ref<EstadoVuelo | null>(null)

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
  filtro.value ? props.vuelos.filter((v) => v.estadoActual === filtro.value) : props.vuelos,
)
</script>

<template>
  <section class="lista" aria-label="Lista de vuelos">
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
