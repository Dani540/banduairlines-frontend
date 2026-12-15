<script setup lang="ts">
import { computed } from 'vue'
import type { EstadoVuelo, ResumenVuelo } from '../tipos'

const props = defineProps<{ vuelos: ResumenVuelo[] }>()
// Se usa al hacer clic en un indicador para filtrar la tabla.
defineEmits<{ filtrar: [estado: EstadoVuelo | null] }>()

type Tono = 'total' | 'vuelo' | 'demora' | 'cancelado'

interface Indicador {
  tono: Tono
  titulo: string
  valor: number
  unidad: string
  detalle: string
}

function porcentaje(parte: number, total: number): string {
  return total ? `${((parte / total) * 100).toFixed(1).replace('.', ',')} %` : '0 %'
}

function plural(n: number, singular: string, varios: string): string {
  return n === 1 ? singular : varios
}

const indicadores = computed<Indicador[]>(() => {
  const total = props.vuelos.length
  const cuenta = (estado: EstadoVuelo) => props.vuelos.filter((v) => v.estadoActual === estado).length
  const enVuelo = cuenta('EN_VUELO')
  const despegando = cuenta('DESPEGADO')
  const retrasados = props.vuelos.filter((v) => v.estadoActual === 'RETRASADO')
  const cancelados = cuenta('CANCELADO')
  const promedio = retrasados.length
    ? Math.round(retrasados.reduce((suma, v) => suma + v.retrasoMinutos, 0) / retrasados.length)
    : 0

  return [
    {
      tono: 'total',
      titulo: 'Vuelos programados del día',
      valor: total,
      unidad: plural(total, 'vuelo', 'vuelos'),
      detalle: `${cuenta('ATERRIZADO')} ${plural(cuenta('ATERRIZADO'), 'aterrizado', 'aterrizados')}`,
    },
    {
      tono: 'vuelo',
      titulo: 'En vuelo',
      valor: enVuelo,
      unidad: porcentaje(enVuelo, total),
      detalle: despegando ? `${despegando} despegando` : 'Ninguno despegando',
    },
    {
      tono: 'demora',
      titulo: 'Demoras operacionales',
      valor: retrasados.length,
      unidad: porcentaje(retrasados.length, total),
      detalle: retrasados.length ? `Retraso promedio de ${promedio} min` : 'Sin demoras',
    },
    {
      tono: 'cancelado',
      titulo: 'Cancelaciones',
      valor: cancelados,
      unidad: porcentaje(cancelados, total),
      detalle: cancelados ? `${cancelados} ${plural(cancelados, 'vuelo cancelado', 'vuelos cancelados')}` : 'Sin cancelaciones',
    },
  ]
})
</script>

<template>
  <section class="resumen" aria-label="Resumen de operaciones del día">
    <article v-for="i in indicadores" :key="i.tono" class="resumen__indicador" :class="`resumen__indicador--${i.tono}`">
      <h2 class="resumen__titulo">{{ i.titulo }}</h2>
      <p class="resumen__valor">
        <strong>{{ i.valor }}</strong>
        <span>{{ i.unidad }}</span>
      </p>
      <p class="resumen__detalle">{{ i.detalle }}</p>
    </article>
  </section>
</template>

<style scoped>
.resumen {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(13rem, 1fr));
  gap: 1rem;
}
.resumen__indicador {
  display: grid;
  gap: 0.35rem;
  border: 1px solid #dbe3ee;
  border-top: 4px solid var(--acento);
  border-radius: 12px;
  padding: 1rem 1.1rem;
  background: #fff;
}
.resumen__indicador--total { --acento: #0f2744; --valor: #0b2c5f; }
.resumen__indicador--vuelo { --acento: #1f4fbf; --valor: #1f4fbf; }
.resumen__indicador--demora { --acento: #d98a00; --valor: #8a5200; }
.resumen__indicador--cancelado { --acento: #c62828; --valor: #a12727; }
.resumen__titulo {
  margin: 0;
  font-size: 0.7rem;
  font-weight: 700;
  text-transform: uppercase;
  color: #64748b;
}
.resumen__valor {
  display: flex;
  align-items: baseline;
  gap: 0.4rem;
  margin: 0;
}
.resumen__valor strong {
  font-size: 2rem;
  line-height: 1.1;
  color: var(--valor);
}
.resumen__valor span {
  font-size: 0.85rem;
  font-weight: 600;
  color: var(--valor);
}
.resumen__detalle {
  margin: 0;
  font-size: 0.8rem;
  color: #64748b;
}
</style>
