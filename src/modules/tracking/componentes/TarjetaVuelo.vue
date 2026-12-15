<script setup lang="ts">
import { computed } from 'vue'
import { ciudad } from '../dominio/aeropuertos'
import { formatearDia, formatearHora, haceCuanto } from '../dominio/tiempo'
import type { ResumenVuelo } from '../tipos'
import EstadoBadge from './EstadoBadge.vue'

const props = defineProps<{ vuelo: ResumenVuelo; activo: boolean }>()

// La tarjeta vive dentro de un <button>: solo admite contenido en línea (span, strong, svg).
const vista = computed(() => {
  const v = props.vuelo
  return {
    origen: { iata: v.origenIata, ciudad: ciudad(v.origenIata) },
    destino: { iata: v.destinoIata, ciudad: ciudad(v.destinoIata) },
    hora: formatearHora(v.salidaProgramada, v.origenIata),
    dia: formatearDia(v.salidaProgramada, v.origenIata),
    cancelado: v.estadoActual === 'CANCELADO',
    retraso: v.estadoActual === 'RETRASADO' && v.retrasoMinutos > 0 ? `Retraso de ${v.retrasoMinutos} min` : '',
    actualizado: haceCuanto(v.ultimaActualizacion),
  }
})
</script>

<template>
  <span class="tarjeta" :class="{ 'tarjeta--activa': activo, 'tarjeta--cancelada': vista.cancelado }">
    <span class="tarjeta__cabecera">
      <span class="tarjeta__codigo">
        <span class="tarjeta__sigla" aria-hidden="true">{{ vuelo.codigoVuelo.slice(0, 2) }}</span>
        <strong>{{ vuelo.codigoVuelo }}</strong>
      </span>
      <EstadoBadge :estado="vuelo.estadoActual" />
    </span>

    <span class="tarjeta__ruta">
      <span class="tarjeta__extremo">
        <strong>{{ vista.origen.iata }}</strong>
        <span>{{ vista.origen.ciudad }}</span>
      </span>
      <span class="tarjeta__sentido" aria-hidden="true">
        <svg viewBox="0 0 24 24">
          <path d="M21 16v-2l-8-5V3.5a1.5 1.5 0 0 0-3 0V9l-8 5v2l8-2.5V19l-2 1.5V22l3.5-1 3.5 1v-1.5L13 19v-5.5z" />
        </svg>
      </span>
      <span class="tarjeta__solo-lector">a</span>
      <span class="tarjeta__extremo tarjeta__extremo--destino">
        <strong>{{ vista.destino.iata }}</strong>
        <span>{{ vista.destino.ciudad }}</span>
      </span>
    </span>

    <span class="tarjeta__salida">
      <span class="tarjeta__etiqueta">{{ vista.cancelado ? 'Salida cancelada' : 'Salida programada' }}</span>
      <span>
        <strong class="tarjeta__hora">{{ vista.hora }}</strong>
        {{ vista.dia }}, hora local
      </span>
      <span v-if="vista.retraso" class="tarjeta__retraso">{{ vista.retraso }}</span>
    </span>

    <span class="tarjeta__pie">
      <span>Actualizado {{ vista.actualizado }}</span>
      <span class="tarjeta__accion">{{ activo ? 'Seleccionado en inspector' : 'Ver detalle' }}</span>
    </span>
  </span>
</template>

<style scoped>
.tarjeta {
  display: grid;
  gap: 0.75rem;
  border: 1px solid #dbe3ee;
  border-left: 4px solid transparent;
  border-radius: 10px;
  padding: 0.85rem 1rem;
  background: #fff;
  color: #1e293b;
  text-align: left;
}
.tarjeta--activa {
  border-color: #bccdf5;
  border-left-color: #005ce6;
  background: #f5f8ff;
}
.tarjeta__cabecera,
.tarjeta__pie {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: space-between;
  gap: 0.4rem 0.75rem;
}
.tarjeta__codigo {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  color: #0b2c5f;
}
.tarjeta__sigla {
  display: inline-grid;
  place-items: center;
  width: 1.9rem;
  height: 1.9rem;
  border-radius: 6px;
  background: #0f2744;
  color: #fff;
  font-size: 0.75rem;
  font-weight: 700;
}
.tarjeta__ruta {
  display: grid;
  grid-template-columns: minmax(0, 1fr) auto minmax(0, 1fr);
  align-items: center;
  gap: 0.5rem;
}
.tarjeta__extremo {
  display: grid;
  min-width: 0;
}
.tarjeta__extremo strong {
  font-size: 1.5rem;
  line-height: 1.2;
  color: #0b2c5f;
}
.tarjeta__extremo span {
  overflow: hidden;
  font-size: 0.8rem;
  color: #64748b;
  text-overflow: ellipsis;
  white-space: nowrap;
}
.tarjeta__extremo--destino {
  text-align: right;
}
.tarjeta__sentido svg {
  display: block;
  width: 1.2rem;
  height: 1.2rem;
  fill: #6ea4ff;
  transform: rotate(90deg);
}
.tarjeta__salida {
  display: grid;
  gap: 0.15rem;
  border-top: 1px solid #edf1f7;
  padding-top: 0.6rem;
  font-size: 0.85rem;
  color: #475569;
}
.tarjeta__etiqueta {
  font-size: 0.7rem;
  font-weight: 700;
  text-transform: uppercase;
  color: #64748b;
}
.tarjeta__hora {
  margin-right: 0.25rem;
  font-size: 1.1rem;
  color: #0b2c5f;
}
.tarjeta__retraso {
  font-weight: 600;
  color: #8a5200;
}
.tarjeta--cancelada .tarjeta__extremo strong,
.tarjeta--cancelada .tarjeta__hora {
  text-decoration: line-through;
  color: #a12727;
}
.tarjeta__pie {
  font-size: 0.75rem;
  color: #64748b;
}
.tarjeta__accion {
  font-weight: 600;
  color: #005ce6;
}
.tarjeta__solo-lector {
  position: absolute;
  width: 1px;
  height: 1px;
  overflow: hidden;
  clip-path: inset(50%);
  white-space: nowrap;
}
</style>
