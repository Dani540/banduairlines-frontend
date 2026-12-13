<script setup lang="ts">
import { ref, useId } from 'vue'
import { fuente } from '../api/fuente'
import { hoyChile } from '../dominio/tiempo'
import type { ApiError, SeguimientoVuelo } from '../tipos'

const emit = defineEmits<{ encontrado: [seg: SeguimientoVuelo]; error: [e: ApiError] }>()

const SIN_SEGUIMIENTO = 'No hay seguimiento para ese código'

const idCodigo = useId()
const idFecha = useId()
const codigo = ref('')
const fecha = ref('')
const aviso = ref('')
const buscando = ref(false)

// La API no filtra por fecha: el vuelo se entrega igual y solo se avisa si sale otro día.
function avisoDeFecha(seg: SeguimientoVuelo, pedida: string): string {
  const dia = seg.salidaProgramada.slice(0, 10)
  if (dia === pedida) return ''
  return `El vuelo ${seg.codigoVuelo} más próximo sale el ${dia.slice(8)}-${dia.slice(5, 7)}`
}

async function buscar() {
  if (buscando.value) return
  codigo.value = codigo.value.replace(/\s+/g, '').toUpperCase()
  aviso.value = codigo.value ? '' : 'Escribe un código de vuelo.'
  if (!codigo.value) return

  const pedida = fecha.value || hoyChile()
  buscando.value = true
  try {
    const seg = await fuente.obtenerPorCodigo(codigo.value)
    aviso.value = avisoDeFecha(seg, pedida)
    emit('encontrado', seg)
  } catch (e) {
    const error = e as ApiError
    emit('error', error.status === 404 ? { ...error, message: SIN_SEGUIMIENTO } : error)
  } finally {
    buscando.value = false
  }
}
</script>

<template>
  <form class="buscador" role="search" aria-label="Buscar vuelo" @submit.prevent="buscar">
    <div class="buscador__campo">
      <label :for="idCodigo">Código de vuelo</label>
      <div class="buscador__control">
        <svg viewBox="0 0 24 24" aria-hidden="true">
          <path
            d="M2.5 19h19v2h-19zm19.6-9.4a1.5 1.5 0 0 0-1.8-1L15 10 8.1 3.6 6.2 4.1l4.1 7.2-5 1.3-2-1.6-1.4.4 2.6 4.5 1.6-.4 5.3-1.4 4.4-1.2L21 11.5a1.5 1.5 0 0 0 1.1-1.9z"
          />
        </svg>
        <input
          :id="idCodigo"
          v-model="codigo"
          type="text"
          placeholder="CL-1291"
          autocomplete="off"
          autocapitalize="characters"
          spellcheck="false"
        />
      </div>
    </div>

    <div class="buscador__campo">
      <label :for="idFecha">Fecha operacional (opcional)</label>
      <div class="buscador__control">
        <input :id="idFecha" v-model="fecha" type="date" />
      </div>
    </div>

    <button type="submit" class="buscador__boton" :disabled="buscando">
      {{ buscando ? 'Rastreando…' : 'Rastrear' }}
    </button>

    <p class="buscador__aviso" role="status">{{ aviso }}</p>
  </form>
</template>

<style scoped>
.buscador {
  display: flex;
  flex-wrap: wrap;
  align-items: flex-end;
  gap: 0.75rem 1rem;
  border: 1px solid #dbe6ff;
  border-radius: 8px;
  padding: 0.9rem 1rem;
  background: #eff4ff;
}
.buscador__campo {
  display: grid;
  flex: 1 1 12rem;
  gap: 0.3rem;
  max-width: 16rem;
  min-width: 0;
}
.buscador label {
  font-size: 0.75rem;
  font-weight: 600;
  text-transform: uppercase;
  color: #475569;
}
.buscador__control {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  border: 1px solid #d9d9d9;
  border-radius: 6px;
  padding: 0 0.6rem;
  background: #fff;
}
.buscador__control:focus-within {
  outline: 2px solid #005ce6;
  outline-offset: 1px;
}
.buscador__control svg {
  flex: none;
  width: 1.1rem;
  height: 1.1rem;
  fill: #64748b;
}
.buscador__control input {
  flex: 1;
  min-width: 0;
  height: 2.4rem;
  border: 0;
  padding: 0;
  outline: none;
  background: transparent;
  font: inherit;
}
.buscador__boton {
  margin-left: auto;
  height: 2.5rem;
  border: 0;
  border-radius: 6px;
  padding: 0 2.5rem;
  background: #005ce6;
  color: #fff;
  font: inherit;
  font-weight: 600;
  cursor: pointer;
}
.buscador__boton:disabled {
  opacity: 0.7;
  cursor: progress;
}
.buscador__aviso {
  flex-basis: 100%;
  margin: 0;
  font-size: 0.9rem;
  font-weight: 600;
  color: #0b2c5f;
}
/* Vacío no ocupa espacio, pero sigue presente para que el lector de pantalla anuncie el texto. */
.buscador__aviso:empty {
  position: absolute;
}
@media (max-width: 560px) {
  .buscador__campo {
    flex-basis: 100%;
    max-width: none;
  }
  .buscador__boton {
    width: 100%;
  }
}
</style>
