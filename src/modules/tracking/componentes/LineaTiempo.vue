<script setup lang="ts">
import { ETIQUETA_ESTADO } from '../dominio/estados'
import { formatearDia, formatearHora } from '../dominio/tiempo'
import type { EventoEstado, OrigenEvento } from '../tipos'

// El historial ya llega del más reciente al más antiguo.
defineProps<{ historial: EventoEstado[] }>()
// Como en el Figma, el próximo hito encabeza la línea; lo aporta el inspector.
defineSlots<{ proximo?(): unknown }>()

const ORIGEN: Record<OrigenEvento, string> = { SISTEMA: 'Sistema', MANUAL: 'Manual' }

// Un visto verde sobre un retraso o una cancelación se leería como "todo bien".
function esAlerta(evento: EventoEstado): boolean {
  return evento.estadoNuevo === 'RETRASADO' || evento.estadoNuevo === 'CANCELADO'
}
</script>

<template>
  <section class="linea">
    <header class="linea__cabecera">
      <h3>Línea de tiempo operacional</h3>
      <span>Hora de Chile</span>
    </header>

    <ol v-if="historial.length">
      <li v-if="$slots.proximo" class="linea__nodo linea__nodo--proximo">
        <span class="linea__punto" aria-hidden="true" />
        <div class="linea__proximo"><slot name="proximo" /></div>
      </li>
      <li
        v-for="(evento, i) in historial"
        :key="evento.idEvento"
        class="linea__nodo"
        :class="{ 'linea__nodo--actual': i === 0, 'linea__nodo--alerta': i === 0 && esAlerta(evento) }"
      >
        <span class="linea__punto" aria-hidden="true">{{ i === 0 ? (esAlerta(evento) ? '!' : '✓') : '' }}</span>
        <div class="linea__texto">
          <p class="linea__titulo">
            <template v-if="evento.estadoAnterior === null">Vuelo registrado</template>
            <template v-else>
              <span class="linea__anterior">{{ ETIQUETA_ESTADO[evento.estadoAnterior] }}</span>
              <span class="linea__flecha" aria-hidden="true">→</span>
              <span class="linea__solo-lector">pasa a</span>
              <span>{{ ETIQUETA_ESTADO[evento.estadoNuevo] }}</span>
            </template>
          </p>
          <p class="linea__detalle">
            <span class="linea__origen">{{ ORIGEN[evento.origen] }}{{ evento.motivo ? ':' : '' }}</span>
            {{ evento.motivo }}
          </p>
        </div>
        <time class="linea__momento" :datetime="evento.fechaCambio">
          <span class="linea__hora">{{ formatearHora(evento.fechaCambio) }}</span>
          <span class="linea__dia">{{ formatearDia(evento.fechaCambio) }}</span>
        </time>
      </li>
    </ol>
    <p v-else class="linea__vacia">Todavía no hay cambios de estado.</p>
  </section>
</template>

<style scoped>
.linea__cabecera {
  display: flex;
  flex-wrap: wrap;
  align-items: baseline;
  justify-content: space-between;
  gap: 0.25rem 1rem;
  margin-bottom: 0.75rem;
}
.linea__cabecera h3 {
  margin: 0;
  font-size: 1.05rem;
  color: #0b2c5f;
}
.linea__cabecera span {
  font-size: 0.75rem;
  text-transform: uppercase;
  color: #64748b;
}
ol {
  list-style: none;
  margin: 0;
  padding: 0;
}
.linea__nodo {
  position: relative;
  display: grid;
  grid-template-columns: 1rem minmax(0, 1fr) auto;
  gap: 0 0.75rem;
  align-items: start;
  padding-bottom: 1rem;
}
.linea__nodo:last-child {
  padding-bottom: 0;
}
/* El tramo llega hasta el punto del nodo siguiente. */
.linea__nodo:not(:last-child)::before {
  content: '';
  position: absolute;
  top: 1.1rem;
  bottom: -0.15rem;
  left: calc(0.5rem - 1px);
  width: 2px;
  background: #d9d9d9;
}
.linea__punto {
  display: grid;
  place-items: center;
  width: 1rem;
  height: 1rem;
  margin-top: 0.15rem;
  border-radius: 50%;
  background: #d9d9d9;
  color: #fff;
  font-size: 0.7rem;
  font-weight: 700;
}
.linea__nodo--actual .linea__punto {
  background: #10b981;
}
.linea__nodo--alerta .linea__punto {
  background: #0f172a;
}
.linea__nodo--proximo .linea__punto {
  border: 2px solid #fff;
  box-sizing: border-box;
  background: #005ce6;
  box-shadow: 0 0 0 1px #005ce6;
}
.linea__proximo {
  grid-column: 2 / -1;
  border-radius: 8px;
  padding: 0.6rem 0.75rem;
  background: #eff4ff;
}
.linea__titulo,
.linea__detalle {
  margin: 0;
}
.linea__titulo {
  font-size: 0.95rem;
  font-weight: 600;
  color: #334155;
}
.linea__nodo--actual .linea__titulo {
  font-weight: 700;
  color: #0f172a;
}
.linea__anterior {
  font-weight: 400;
  color: #475569;
}
.linea__flecha {
  margin: 0 0.35em;
  color: #64748b;
}
.linea__detalle {
  margin-top: 0.15rem;
  font-size: 0.85rem;
  color: #475569;
  overflow-wrap: anywhere;
}
.linea__origen {
  font-weight: 600;
}
.linea__momento {
  display: grid;
  justify-items: end;
  font-size: 0.9rem;
  color: #475569;
  white-space: nowrap;
}
.linea__nodo--actual .linea__hora {
  font-weight: 700;
  color: #0f172a;
}
.linea__dia {
  font-size: 0.75rem;
  color: #64748b;
}
.linea__vacia {
  margin: 0;
  color: #64748b;
}
.linea__solo-lector {
  position: absolute;
  width: 1px;
  height: 1px;
  overflow: hidden;
  clip-path: inset(50%);
  white-space: nowrap;
}
</style>
