<script setup lang="ts">
import { computed, onUnmounted, ref, shallowRef, watch } from 'vue'
import { fuente } from '../api/fuente'
import { ciudad } from '../dominio/aeropuertos'
import { formatearDia, formatearHora, horariosEstimados, progreso, proximoHito } from '../dominio/tiempo'
import { usarSesion } from '../sesion'
import type { ApiError, SeguimientoVuelo } from '../tipos'
import EstadoBadge from './EstadoBadge.vue'
import LineaTiempo from './LineaTiempo.vue'
import MensajeError from './MensajeError.vue'

const props = defineProps<{ vueloId: number | null; seguimiento?: SeguimientoVuelo }>()

// El backend actualiza los estados cada minuto.
const REFRESCO_MS = 60_000

const sesion = usarSesion()
const datos = shallowRef<SeguimientoVuelo | null>(null)
const error = shallowRef<ApiError | null>(null)
const ahora = ref(new Date())

let consulta = 0
let intervalo: number | undefined

// Si falla un refresco, los datos anteriores se mantienen junto al error.
async function consultar(vueloId: number) {
  const id = ++consulta
  try {
    const seg = await fuente.obtenerPorId(vueloId)
    if (id !== consulta) return
    datos.value = seg
    error.value = null
  } catch (e) {
    if (id === consulta) error.value = e as ApiError
  }
}

function detener() {
  window.clearInterval(intervalo)
  consulta++
}

function abrir(vueloId: number | null, recibido?: SeguimientoVuelo) {
  detener()
  error.value = null
  ahora.value = new Date()
  datos.value = recibido && recibido.vueloId === vueloId ? recibido : null
  if (vueloId === null) return
  if (!datos.value) void consultar(vueloId)
  intervalo = window.setInterval(() => {
    ahora.value = new Date()
    void consultar(vueloId)
  }, REFRESCO_MS)
}

watch([() => props.vueloId, () => props.seguimiento], ([vueloId, recibido]) => abrir(vueloId, recibido), {
  immediate: true,
})
// Con otra sesión, lo ya cargado deja de valer.
watch(
  () => sesion.value?.token,
  () => abrir(props.vueloId),
)
onUnmounted(detener)

const vista = computed(() => {
  const seg = datos.value
  if (!seg) return null
  const cancelado = seg.estadoActual === 'CANCELADO'
  const horarios = horariosEstimados(seg)
  const desplazado = !cancelado && horarios.desplazamientoMinutos > 0

  function extremo(nombre: 'Salida' | 'Llegada', iata: string, programada: string, estimada: string) {
    const fecha = desplazado ? estimada : programada
    return {
      etiqueta: cancelado ? `${nombre} cancelada` : nombre,
      iata,
      ciudad: ciudad(iata),
      hora: formatearHora(fecha, iata),
      dia: formatearDia(fecha, iata),
      programada: desplazado ? formatearHora(programada, iata) : null,
    }
  }

  return {
    seg,
    cancelado,
    salida: extremo('Salida', seg.origenIata, seg.salidaProgramada, horarios.salidaEstimada),
    llegada: extremo('Llegada', seg.destinoIata, seg.llegadaProgramada, horarios.llegadaEstimada),
  }
})

const hito = computed(() => {
  const seg = datos.value
  const proximo = seg && proximoHito(seg)
  if (!proximo) return null
  const esSalida = proximo.tipo === 'salida'
  const iata = esSalida ? seg.origenIata : seg.destinoIata
  return {
    verbo: esSalida ? 'sale' : 'llega',
    titulo: `${esSalida ? 'Salida desde' : 'Aterrizaje en'} ${ciudad(iata)} (${iata})`,
    hora: formatearHora(proximo.fecha, iata),
    dia: formatearDia(proximo.fecha, iata),
  }
})

const avance = computed(() => {
  const trayecto = datos.value && progreso(datos.value, ahora.value)
  if (!trayecto) return null
  const min = trayecto.minutosRestantes
  const horas = Math.floor(min / 60)
  const restante = horas ? `${horas} h ${min % 60} min` : `${min} min`
  return { porcentaje: trayecto.porcentaje, texto: min > 0 ? `Quedan ${restante}` : 'Por aterrizar' }
})

const motivo = computed(() => {
  const estado = datos.value?.estadoActual
  if (estado !== 'RETRASADO' && estado !== 'CANCELADO') return null
  const evento = datos.value?.historial.find((e) => e.estadoNuevo === estado)
  if (!evento) return null
  return {
    titulo: estado === 'RETRASADO' ? 'Motivo de demora' : 'Motivo de cancelación',
    texto: evento.motivo ?? (evento.origen === 'SISTEMA' ? 'Reprogramado por el sistema' : 'Sin motivo informado'),
  }
})

function imprimir() {
  window.print()
}
</script>

<template>
  <article v-if="vueloId !== null" class="inspector">
    <MensajeError :error="error" />
    <p v-if="!vista && !error" class="inspector__aviso" role="status">Cargando vuelo…</p>

    <template v-if="vista">
      <header>
        <p class="inspector__ceja">Estado de vuelo</p>
        <h2 class="inspector__titular" aria-live="polite">
          <span>{{ vista.seg.codigoVuelo }}</span>
          <span class="inspector__solo-lector">, </span>
          <EstadoBadge :estado="vista.seg.estadoActual" tamano="grande" />
          <template v-if="hito">
            <span class="inspector__solo-lector">, </span>
            <span>{{ hito.verbo }} {{ hito.hora }}</span>
          </template>
        </h2>
      </header>

      <div class="inspector__tarjeta" :class="{ 'inspector__tarjeta--cancelado': vista.cancelado }">
        <div class="inspector__ruta">
          <p>
            <strong>{{ vista.salida.iata }}</strong>
            <span>{{ vista.salida.ciudad }}</span>
          </p>
          <span class="inspector__sentido" aria-hidden="true">→</span>
          <span class="inspector__solo-lector">a</span>
          <p class="inspector__destino">
            <strong>{{ vista.llegada.iata }}</strong>
            <span>{{ vista.llegada.ciudad }}</span>
          </p>
        </div>

        <div class="inspector__horarios">
          <dl v-for="extremo in [vista.salida, vista.llegada]" :key="extremo.etiqueta">
            <dt>{{ extremo.etiqueta }}</dt>
            <dd class="inspector__hora">{{ extremo.hora }}</dd>
            <dd>{{ extremo.dia }}</dd>
            <dd v-if="extremo.programada" class="inspector__cambio">
              Estimada. Programada <s>{{ extremo.programada }}</s>
            </dd>
            <dd v-else-if="!vista.cancelado">Programada</dd>
          </dl>
        </div>

        <div v-if="avance" class="inspector__avance">
          <div
            class="inspector__barra"
            role="progressbar"
            aria-label="Avance del vuelo"
            aria-valuemin="0"
            aria-valuemax="100"
            :aria-valuenow="avance.porcentaje"
          >
            <span class="inspector__relleno" :style="{ width: `${avance.porcentaje}%` }" />
            <span class="inspector__avion" aria-hidden="true" :style="{ left: `${avance.porcentaje}%` }">
              <svg viewBox="0 0 24 24">
                <path d="M21 16v-2l-8-5V3.5a1.5 1.5 0 0 0-3 0V9l-8 5v2l8-2.5V19l-2 1.5V22l3.5-1 3.5 1v-1.5L13 19v-5.5z" />
              </svg>
            </span>
          </div>
          <p>
            <span>{{ avance.porcentaje }}% completado</span>
            <strong>{{ avance.texto }}</strong>
          </p>
        </div>
      </div>
      <p class="inspector__nota">Horas en la zona local de cada aeropuerto.</p>

      <p v-if="motivo" class="inspector__motivo"><strong>{{ motivo.titulo }}:</strong> {{ motivo.texto }}</p>

      <LineaTiempo :historial="vista.seg.historial">
        <template v-if="hito" #proximo>
          <p class="inspector__hito-cabecera">
            <span>Próximo hito estimado</span>
            <strong>{{ hito.hora }}</strong>
          </p>
          <p class="inspector__hito-titulo">{{ hito.titulo }}</p>
          <p class="inspector__hito-detalle">{{ hito.dia }}, hora local</p>
        </template>
      </LineaTiempo>

      <button type="button" class="inspector__imprimir" @click="imprimir">Imprimir itinerario</button>
    </template>
  </article>
</template>

<style scoped>
.inspector {
  display: grid;
  align-content: start;
  gap: 1rem;
  min-width: 0;
  border-radius: 12px;
  padding: 1.25rem;
  background: #fff;
}
/* El modal ya trae su propio margen. */
dialog .inspector {
  padding: 0;
}
.inspector p,
.inspector dl,
.inspector dd {
  margin: 0;
}
.inspector__aviso,
.inspector__nota {
  color: #64748b;
}
.inspector__nota {
  margin-top: -0.5rem !important;
  font-size: 0.8rem;
}
.inspector__ceja {
  font-size: 0.75rem;
  font-weight: 700;
  text-transform: uppercase;
  color: #005ce6;
}
.inspector__titular {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 0.4rem 0.75rem;
  margin: 0.35rem 0 0;
  font-size: 1.4rem;
  color: #0b2c5f;
}

.inspector__tarjeta {
  display: grid;
  gap: 1rem;
  border-radius: 10px;
  padding: 1rem;
  background: #0f2744;
  color: #fff;
}
.inspector__ruta {
  display: grid;
  grid-template-columns: minmax(0, 1fr) auto minmax(0, 1fr);
  align-items: center;
  gap: 0.75rem;
}
.inspector__ruta p {
  display: grid;
}
.inspector__ruta strong {
  font-size: 1.8rem;
}
.inspector__ruta p span,
.inspector__horarios dt,
.inspector__horarios dd,
.inspector__avance p {
  color: #b4c2d8;
  font-size: 0.85rem;
}
.inspector__sentido {
  font-size: 1.4rem;
  color: #6ea4ff;
}
.inspector__destino {
  text-align: right;
}
.inspector__horarios {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 0.75rem;
  border-top: 1px solid #33496a;
  padding-top: 1rem;
}
.inspector__horarios dl {
  border-radius: 8px;
  padding: 0.6rem 0.75rem;
  background: #182739;
}
.inspector__horarios dt {
  text-transform: uppercase;
  font-size: 0.75rem;
}
.inspector__horarios .inspector__hora {
  font-size: 1.6rem;
  font-weight: 700;
  color: #fff;
}
.inspector__horarios .inspector__cambio {
  color: #fff;
}
.inspector__tarjeta--cancelado .inspector__ruta strong,
.inspector__tarjeta--cancelado .inspector__hora {
  text-decoration: line-through;
}
.inspector__barra {
  position: relative;
  height: 6px;
  margin: 0.5rem 0.75rem;
  border-radius: 999px;
  background: #607a9e;
}
.inspector__relleno {
  display: block;
  height: 100%;
  border-radius: 999px;
  background: #005ce6;
}
.inspector__avion {
  position: absolute;
  top: 50%;
  display: grid;
  place-items: center;
  width: 1.5rem;
  height: 1.5rem;
  border-radius: 50%;
  background: #005ce6;
  transform: translate(-50%, -50%);
}
.inspector__avion svg {
  width: 1rem;
  height: 1rem;
  fill: #fff;
  transform: rotate(90deg);
}
.inspector__avance p {
  display: flex;
  flex-wrap: wrap;
  justify-content: space-between;
  gap: 0.25rem 1rem;
  margin-top: 0.5rem;
}
.inspector__avance strong {
  color: #fff;
}

.inspector__motivo {
  border: 1px solid #d9d9d9;
  border-left: 4px solid #0f2744;
  border-radius: 6px;
  padding: 0.6rem 0.75rem;
  overflow-wrap: anywhere;
}

.inspector__hito-cabecera {
  display: flex;
  justify-content: space-between;
  gap: 1rem;
  font-size: 0.8rem;
  font-weight: 700;
  color: #005ce6;
}
.inspector__hito-cabecera span {
  text-transform: uppercase;
}
.inspector__hito-titulo {
  font-weight: 700;
}
.inspector__hito-detalle {
  font-size: 0.85rem;
  color: #475569;
}

.inspector__imprimir {
  justify-self: center;
  border: 1px solid #94a3b8;
  border-radius: 6px;
  padding: 0.5rem 2rem;
  background: #fff;
  color: #0b2c5f;
  font: inherit;
  cursor: pointer;
}
.inspector__solo-lector {
  position: absolute;
  width: 1px;
  height: 1px;
  overflow: hidden;
  clip-path: inset(50%);
  white-space: nowrap;
}
</style>
