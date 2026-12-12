<script setup lang="ts">
import { computed, ref, useId, watch } from 'vue'
import { crearError, esApiError } from '../api/errores'
import { fuente } from '../api/fuente'
import { ruta } from '../dominio/aeropuertos'
import { formatearDia, formatearHora } from '../dominio/tiempo'
import { destinosManuales, esTerminal, razonNoPermitido, requiereMotivo } from '../dominio/transiciones'
import type { ActualizarEstado, ApiError, EstadoVuelo, SeguimientoVuelo } from '../tipos'
import EstadoBadge from './EstadoBadge.vue'
import MensajeError from './MensajeError.vue'
import ModalBase from './ModalBase.vue'

interface OpcionEstado {
  estado: EstadoVuelo
  etiqueta: string
}

const OPCIONES_ESTADO: readonly OpcionEstado[] = [
  { estado: 'PROGRAMADO', etiqueta: 'Programado' },
  { estado: 'EMBARCANDO', etiqueta: 'Embarcando' },
  { estado: 'DESPEGADO', etiqueta: 'Despegado / En vuelo' },
  { estado: 'ATERRIZADO', etiqueta: 'Aterrizado' },
  { estado: 'RETRASADO', etiqueta: 'Retrasado' },
  { estado: 'CANCELADO', etiqueta: 'Cancelado' },
]

const CAUSAS_OPERACIONALES: readonly string[] = [
  'Condiciones meteorológicas adversas',
  'Mantenimiento técnico no programado',
  'Congestión en pista o tráfico aéreo',
  'Disponibilidad de tripulación',
  'Reprogramación operacional',
  'Operación normal / Cumplimiento de itinerario',
]

const MAX_MOTIVO = 500
const CAMPOS_CONOCIDOS = new Set(['nuevoEstado', 'retrasoMinutos', 'motivo'])
const SIN_SESION = 'Inicia sesión con una cuenta de administrador para actualizar el estado de un vuelo.'

const props = defineProps<{ vueloId: number | null }>()
const emit = defineEmits<{ cerrar: []; actualizado: [seg: SeguimientoVuelo] }>()

const idRetraso = useId()
const idCausa = useId()
const idComentario = useId()

const vuelo = ref<SeguimientoVuelo | null>(null)
const cargando = ref(false)
const enviando = ref(false)
const errorCarga = ref<ApiError | null>(null)
const errorEnvio = ref<ApiError | null>(null)

const nuevoEstado = ref<EstadoVuelo | null>(null)
const retrasoTexto = ref<string | number>('')
const causa = ref('')
const comentario = ref('')

const permitidos = computed<EstadoVuelo[]>(() => (vuelo.value ? destinosManuales(vuelo.value.estadoActual) : []))
const sinTransiciones = computed(() => vuelo.value !== null && permitidos.value.length === 0)

const opciones = computed(() =>
  OPCIONES_ESTADO.map((op) => {
    const actual = vuelo.value?.estadoActual
    const habilitada = actual !== undefined && permitidos.value.includes(op.estado)
    const razon = actual ? razonNoPermitido(actual, op.estado) : null
    return { ...op, habilitada, razon }
  }),
)

const esRetrasado = computed(() => nuevoEstado.value === 'RETRASADO')
const motivoObligatorio = computed(() => nuevoEstado.value !== null && requiereMotivo(nuevoEstado.value))

const motivoCompuesto = computed(() => {
  const c = causa.value.trim()
  const d = comentario.value.trim()
  if (c && d) return `${c}. ${d}`
  return c || d
})

const excedeMotivo = computed(() => motivoCompuesto.value.length > MAX_MOTIVO)

const horarioResumen = computed(() => {
  const v = vuelo.value
  if (!v) return ''
  const dia = formatearDia(v.salidaProgramada, v.origenIata)
  const salida = formatearHora(v.salidaProgramada, v.origenIata)
  const llegada = formatearHora(v.llegadaProgramada, v.destinoIata)
  return `${dia} · ${salida} – ${llegada}`
})

const mensajeSinTransiciones = computed(() => {
  const v = vuelo.value
  if (!v) return ''
  if (esTerminal(v.estadoActual)) {
    return 'Este vuelo se encuentra en un estado terminal y no admite nuevos cambios manuales.'
  }
  return 'Este vuelo ya despegó y su estado avanza automáticamente según el horario.'
})

// Los errores por campo conocido se muestran junto a su input; el resto permanece en el aviso general.
const errorEnvioGeneral = computed<ApiError | null>(() => {
  const e = errorEnvio.value
  if (!e) return null
  return { ...e, details: e.details.filter((d) => !CAMPOS_CONOCIDOS.has(d.campo)) }
})

function erroresCampo(campo: 'nuevoEstado' | 'retrasoMinutos' | 'motivo'): string[] {
  return errorEnvio.value?.details.filter((d) => d.campo === campo).map((d) => d.mensaje) ?? []
}

function reiniciarFormulario() {
  nuevoEstado.value = null
  retrasoTexto.value = ''
  causa.value = ''
  comentario.value = ''
  errorEnvio.value = null
}

let consulta = 0
async function cargarVuelo(id: number) {
  const turno = ++consulta
  vuelo.value = null
  errorCarga.value = null
  reiniciarFormulario()
  cargando.value = true
  try {
    const seg = await fuente.obtenerPorId(id)
    if (turno !== consulta) return
    vuelo.value = seg
  } catch (err) {
    if (turno !== consulta) return
    errorCarga.value = esApiError(err)
      ? err
      : crearError(0, 'ERROR_INESPERADO', 'No se pudo cargar la información del vuelo.', `/api/v1/tracking/vuelos/${id}`)
  } finally {
    if (turno === consulta) cargando.value = false
  }
}

watch(
  () => props.vueloId,
  (id) => {
    if (id === null) {
      consulta++
      vuelo.value = null
      cargando.value = false
      errorCarga.value = null
      reiniciarFormulario()
      return
    }
    void cargarVuelo(id)
  },
  { immediate: true },
)

watch(nuevoEstado, (estado) => {
  if (estado !== 'RETRASADO') retrasoTexto.value = ''
  if (errorEnvio.value?.code === 'TRANSICION_ESTADO_INVALIDA') errorEnvio.value = null
})

function limpiarErrorEnvio() {
  if (errorEnvio.value) errorEnvio.value = null
}

function cerrarModal() {
  if (enviando.value) return
  emit('cerrar')
}

async function confirmarCambio() {
  if (props.vueloId === null || !vuelo.value || enviando.value || sinTransiciones.value) return

  if (!nuevoEstado.value) {
    errorEnvio.value = crearError(
      400,
      'VALIDACION',
      'Selecciona el nuevo estado operativo antes de confirmar.',
      `/api/v1/admin/tracking/vuelos/${props.vueloId}/estado`,
      [{ campo: 'nuevoEstado', mensaje: 'El nuevo estado es obligatorio.' }],
    )
    return
  }

  const cuerpo: ActualizarEstado = { nuevoEstado: nuevoEstado.value }

  if (motivoCompuesto.value) {
    cuerpo.motivo = motivoCompuesto.value
  }

  if (esRetrasado.value) {
    const limpio = String(retrasoTexto.value ?? '').trim()
    if (limpio !== '') {
      const numero = Number(limpio)
      if (!Number.isFinite(numero) || !Number.isInteger(numero)) {
        errorEnvio.value = crearError(
          400,
          'VALIDACION',
          'Revisa los datos ingresados.',
          `/api/v1/admin/tracking/vuelos/${props.vueloId}/estado`,
          [{ campo: 'retrasoMinutos', mensaje: 'Ingresa un número entero de minutos mayor a cero.' }],
        )
        return
      }
      cuerpo.retrasoMinutos = numero
    }
  }

  enviando.value = true
  errorEnvio.value = null
  try {
    const actualizado = await fuente.actualizarEstado(props.vueloId, cuerpo)
    emit('actualizado', actualizado)
  } catch (err) {
    errorEnvio.value = esApiError(err)
      ? err
      : crearError(
          0,
          'ERROR_INESPERADO',
          'No se pudo actualizar el estado del vuelo.',
          `/api/v1/admin/tracking/vuelos/${props.vueloId}/estado`,
        )
  } finally {
    enviando.value = false
  }
}
</script>

<template>
  <ModalBase :abierto="vueloId !== null" titulo="Cambio manual de estado" @cerrar="cerrarModal">
    <p v-if="cargando" class="modal-estado__cargando">Cargando información del vuelo…</p>

    <div v-else-if="errorCarga" class="modal-estado__error-carga">
      <MensajeError :error="errorCarga" :texto-sin-sesion="SIN_SESION" />
      <button v-if="vueloId !== null" type="button" class="btn btn--secundario" @click="cargarVuelo(vueloId)">
        Reintentar
      </button>
    </div>

    <form v-else-if="vuelo" class="formulario" novalidate @submit.prevent="confirmarCambio">
      <section class="resumen-vuelo" aria-label="Resumen del vuelo">
        <div class="resumen-vuelo__item">
          <span class="resumen-vuelo__etiqueta">Vuelo</span>
          <strong class="resumen-vuelo__valor">{{ vuelo.codigoVuelo }}</strong>
        </div>
        <div class="resumen-vuelo__item">
          <span class="resumen-vuelo__etiqueta">Estado actual</span>
          <div>
            <EstadoBadge :estado="vuelo.estadoActual" />
          </div>
        </div>
        <div class="resumen-vuelo__item">
          <span class="resumen-vuelo__etiqueta">Ruta</span>
          <span class="resumen-vuelo__valor">
            <strong>{{ vuelo.origenIata }} → {{ vuelo.destinoIata }}</strong>
            <span class="resumen-vuelo__detalle">{{ ruta(vuelo.origenIata, vuelo.destinoIata) }}</span>
          </span>
        </div>
        <div class="resumen-vuelo__item">
          <span class="resumen-vuelo__etiqueta">Horario programado</span>
          <span class="resumen-vuelo__valor">
            {{ horarioResumen }}
            <span v-if="vuelo.retrasoMinutos > 0" class="resumen-vuelo__retraso">
              (+{{ vuelo.retrasoMinutos }} min)
            </span>
          </span>
        </div>
      </section>

      <MensajeError :error="errorEnvioGeneral" :texto-sin-sesion="SIN_SESION" />

      <p v-if="sinTransiciones" class="aviso-bloqueado" role="status">
        {{ mensajeSinTransiciones }}
      </p>

      <fieldset class="grupo-estados" :disabled="enviando">
        <legend class="campo__etiqueta">Seleccionar nuevo estado operativo</legend>
        <div class="grid-estados">
          <label
            v-for="op in opciones"
            :key="op.estado"
            class="opcion-estado"
            :class="{
              'opcion-estado--activa': nuevoEstado === op.estado,
              'opcion-estado--deshabilitada': !op.habilitada,
            }"
            :title="op.razon ?? undefined"
          >
            <input
              v-model="nuevoEstado"
              type="radio"
              name="nuevo-estado"
              :value="op.estado"
              :disabled="!op.habilitada"
              class="opcion-estado__radio"
              @change="limpiarErrorEnvio"
            />
            <span class="opcion-estado__texto">
              <span class="opcion-estado__nombre">{{ op.etiqueta }}</span>
              <span v-if="!op.habilitada && op.razon" class="opcion-estado__razon">{{ op.razon }}</span>
            </span>
          </label>
        </div>
        <p v-for="(msg, i) in erroresCampo('nuevoEstado')" :key="`estado-${i}`" class="campo__error" role="alert">
          {{ msg }}
        </p>
      </fieldset>

      <div v-if="esRetrasado" class="campo">
        <label :for="idRetraso" class="campo__etiqueta">
          Minutos de retraso <span class="campo__nota">(opcional, entero mayor a 0)</span>
        </label>
        <input
          :id="idRetraso"
          v-model="retrasoTexto"
          type="number"
          min="1"
          step="1"
          inputmode="numeric"
          placeholder="Ej. 30"
          class="campo__control"
          :class="{ 'campo__control--error': erroresCampo('retrasoMinutos').length > 0 }"
          :aria-invalid="erroresCampo('retrasoMinutos').length > 0"
          :disabled="enviando"
          @input="limpiarErrorEnvio"
        />
        <p v-for="(msg, i) in erroresCampo('retrasoMinutos')" :key="`retraso-${i}`" class="campo__error" role="alert">
          {{ msg }}
        </p>
      </div>

      <template v-if="!sinTransiciones">
        <div class="campo">
          <label :for="idCausa" class="campo__etiqueta">
            Causa / motivo del cambio operativo
            <span class="campo__nota">({{ motivoObligatorio ? 'obligatorio' : 'opcional' }})</span>
          </label>
          <select
            :id="idCausa"
            v-model="causa"
            class="campo__control"
            :class="{
              'campo__control--error':
                erroresCampo('motivo').length > 0 || errorEnvio?.code === 'MOTIVO_REQUERIDO',
            }"
            :disabled="enviando"
            @change="limpiarErrorEnvio"
          >
            <option value="">Selecciona una causa…</option>
            <option v-for="item in CAUSAS_OPERACIONALES" :key="item" :value="item">{{ item }}</option>
          </select>
        </div>

        <div class="campo">
          <label :for="idComentario" class="campo__etiqueta">
            Comentario / justificación operacional
            <span class="campo__nota">({{ motivoObligatorio ? 'obligatorio si no eliges causa' : 'opcional' }})</span>
          </label>
          <textarea
            :id="idComentario"
            v-model="comentario"
            rows="3"
            placeholder="Describe el motivo o detalle contextual del cambio…"
            class="campo__control campo__textarea"
            :class="{
              'campo__control--error':
                excedeMotivo || erroresCampo('motivo').length > 0 || errorEnvio?.code === 'MOTIVO_REQUERIDO',
            }"
            :aria-invalid="
              excedeMotivo || erroresCampo('motivo').length > 0 || errorEnvio?.code === 'MOTIVO_REQUERIDO'
            "
            :disabled="enviando"
            @input="limpiarErrorEnvio"
          />
          <div class="campo__pie">
            <span class="campo__ayuda">Se registra como «causa. comentario».</span>
            <span class="campo__contador" :class="{ 'campo__contador--excedido': excedeMotivo }">
              {{ motivoCompuesto.length }} / {{ MAX_MOTIVO }}
            </span>
          </div>
          <p v-for="(msg, i) in erroresCampo('motivo')" :key="`motivo-${i}`" class="campo__error" role="alert">
            {{ msg }}
          </p>
        </div>
      </template>

      <p class="aviso-propagacion">
        <span class="aviso-propagacion__icono" aria-hidden="true">ℹ</span>
        El nuevo estado queda disponible para Check-In y Búsqueda al confirmar
      </p>
    </form>

    <template #acciones>
      <button type="button" class="btn btn--secundario" :disabled="enviando" @click="cerrarModal">
        Cancelar
      </button>
      <button
        type="button"
        class="btn btn--primario"
        :disabled="cargando || enviando || !vuelo || sinTransiciones"
        @click="confirmarCambio"
      >
        {{ enviando ? 'Confirmando…' : 'Confirmar cambio' }}
      </button>
    </template>
  </ModalBase>
</template>

<style scoped>
.modal-estado__cargando {
  margin: 0.5rem 0;
  color: #475569;
}

.modal-estado__error-carga {
  display: grid;
  gap: 0.75rem;
  justify-items: start;
}

.formulario {
  display: grid;
  gap: 1rem;
}

.resumen-vuelo {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 0.75rem 1rem;
  padding: 0.9rem 1rem;
  border-radius: 10px;
  background: #f1f5f9;
  border: 1px solid #e2e8f0;
}

.resumen-vuelo__item {
  display: grid;
  gap: 0.2rem;
  align-content: start;
}

.resumen-vuelo__etiqueta {
  font-size: 0.72rem;
  font-weight: 700;
  letter-spacing: 0.04em;
  text-transform: uppercase;
  color: #64748b;
}

.resumen-vuelo__valor {
  font-size: 0.92rem;
  color: #0f172a;
  display: flex;
  flex-wrap: wrap;
  gap: 0.25rem 0.45rem;
  align-items: baseline;
}

.resumen-vuelo__detalle {
  font-size: 0.85rem;
  color: #475569;
}

.resumen-vuelo__retraso {
  font-size: 0.85rem;
  font-weight: 600;
  color: #475569;
}

.aviso-bloqueado {
  margin: 0;
  padding: 0.7rem 0.9rem;
  border-radius: 8px;
  background: #f8fafc;
  border: 1px solid #cbd5e1;
  color: #334155;
  font-size: 0.9rem;
}

.grupo-estados {
  border: 0;
  padding: 0;
  margin: 0;
  display: grid;
  gap: 0.5rem;
}

.grid-estados {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 0.55rem;
}

.opcion-estado {
  display: flex;
  align-items: flex-start;
  gap: 0.55rem;
  padding: 0.65rem 0.75rem;
  border-radius: 8px;
  border: 1px solid #cbd5e1;
  background: #f8fafc;
  cursor: pointer;
  transition: border-color 0.15s ease, background-color 0.15s ease;
}

.opcion-estado:hover:not(.opcion-estado--deshabilitada) {
  border-color: #94a3b8;
  background: #f1f5f9;
}

.opcion-estado--activa {
  border-color: #1d4ed8;
  background: #eff6ff;
  box-shadow: 0 0 0 1px #1d4ed8;
}

.opcion-estado--deshabilitada {
  opacity: 0.62;
  background: #f8fafc;
  cursor: not-allowed;
}

.opcion-estado__radio {
  margin-top: 0.2rem;
  accent-color: #1d4ed8;
}

.opcion-estado__texto {
  display: grid;
  gap: 0.15rem;
}

.opcion-estado__nombre {
  font-size: 0.92rem;
  font-weight: 600;
  color: #0f172a;
}

.opcion-estado__razon {
  font-size: 0.76rem;
  line-height: 1.3;
  color: #64748b;
}

.campo {
  display: grid;
  gap: 0.35rem;
}

.campo__etiqueta {
  font-size: 0.78rem;
  font-weight: 700;
  letter-spacing: 0.03em;
  text-transform: uppercase;
  color: #334155;
}

.campo__nota {
  font-weight: 500;
  text-transform: none;
  letter-spacing: 0;
  color: #64748b;
}

.campo__control {
  width: 100%;
  box-sizing: border-box;
  padding: 0.55rem 0.75rem;
  border: 1px solid #cbd5e1;
  border-radius: 8px;
  background: #f8fafc;
  color: #0f172a;
  font: inherit;
  font-size: 0.92rem;
}

.campo__control:focus {
  outline: 2px solid #93c5fd;
  outline-offset: 1px;
  border-color: #1d4ed8;
  background: #fff;
}

.campo__control--error {
  border-color: #dc2626;
  background: #fef2f2;
}

.campo__textarea {
  resize: vertical;
  min-height: 4.5rem;
}

.campo__pie {
  display: flex;
  justify-content: space-between;
  gap: 0.5rem;
  font-size: 0.78rem;
  color: #64748b;
}

.campo__contador--excedido {
  color: #b91c1c;
  font-weight: 700;
}

.campo__error {
  margin: 0;
  font-size: 0.82rem;
  color: #b91c1c;
}

.aviso-propagacion {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  margin: 0;
  padding: 0.65rem 0.85rem;
  border-radius: 8px;
  background: #eff6ff;
  border: 1px solid #bfdbfe;
  color: #1e3a8a;
  font-size: 0.86rem;
}

.aviso-propagacion__icono {
  font-weight: 700;
  flex-shrink: 0;
}

.btn {
  border-radius: 8px;
  padding: 0.55rem 1.1rem;
  font: inherit;
  font-size: 0.92rem;
  font-weight: 600;
  cursor: pointer;
  border: 1px solid transparent;
}

.btn:disabled {
  opacity: 0.55;
  cursor: not-allowed;
}

.btn--secundario {
  background: #fff;
  color: #334155;
  border-color: #cbd5e1;
}

.btn--secundario:hover:not(:disabled) {
  background: #f1f5f9;
}

.btn--primario {
  background: #1d4ed8;
  color: #fff;
}

.btn--primario:hover:not(:disabled) {
  background: #1e40af;
}

@media (max-width: 560px) {
  .resumen-vuelo,
  .grid-estados {
    grid-template-columns: 1fr;
  }
}
</style>
