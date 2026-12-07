<script setup>
import { ref, computed, watch, nextTick, onMounted, onBeforeUnmount } from 'vue'
import cytoscape from 'cytoscape'

// Importamos las tablas JSON
import partnersRaw from '../data/partners.json'
import relationsRaw from '../data/relaciones.json'
import institutionTypesRaw from '../data/institution_type.json'
import classificationsRaw from '../data/classifications.json'
import colabTypesRaw from '../data/colab_type.json'
import partnershipTypesRaw from '../data/partnership_type.json'

const STORAGE_KEY = 'fiu_frontera_partners'
const partnersList = ref([])

// Mapas para cruzar IDs
const instTypeMap = new Map(institutionTypesRaw.map(i => [i.institution_type_id, i.tipo]))
const classificationMap = new Map(classificationsRaw.map(c => [c.classification_id, c.name]))
const colabTypeMap = new Map(colabTypesRaw.map(c => [c.colab_type_id, c.name]))
const partnershipMap = new Map(partnershipTypesRaw.map(p => [p.partnership_id, p.name]))

// Paleta de colores por clasificación para diferenciar los nodos
const classificationColors = {
  1: '#0284c7', // Ecosistema de Salud (Sky)
  2: '#7c3aed', // Ecosistema de Innovación (Violet)
  3: '#2563eb', // Instituciones Públicas (Blue)
  4: '#0d9488', // Asociaciones Gremiales (Teal)
  5: '#e11d48', // Asociaciones de Pacientes (Rose)
  6: '#4f46e5', // Organismos Internacionales (Indigo)
  7: '#059669', // Empresas (Emerald)
  8: '#d97706', // Sin Fines de Lucro (Amber)
  9: '#9333ea', // Educación Superior (Purple)
  11: '#475569' // Experto (Slate)
}

// JOIN de datos
const enrichedPartners = computed(() => {
  return partnersList.value.map(partner => ({
    ...partner,
    institution_type_name: instTypeMap.get(partner.institution_type_id) || 'Desconocido',
    classification_name: classificationMap.get(partner.classification_id) || 'Sin clasificación',
    colab_type_name: colabTypeMap.get(partner.colab_type_id) || 'No definido',
    partnership_name: partnershipMap.get(partner.partnership_type) || 'Otro',
    color: classificationColors[partner.classification_id] || '#64748b'
  }))
})

const uniqueClassifications = computed(() => {
  const seen = new Set()
  return classificationsRaw.filter(item => {
    if (seen.has(item.name)) return false
    seen.add(item.name)
    return true
  })
})

// Estados de Filtros
const selectedClassification = ref('')
const selectedPartnership = ref('')
const selectedColabType = ref('')
const selectedInstType = ref('')
const onlyValidAgreement = ref(false)

// Nodo seleccionado al hacer clic
const selectedNode = ref(null)

// Verifica si existe al menos un filtro activo
const hasActiveFilters = computed(() => {
  return Boolean(
    selectedClassification.value ||
    selectedPartnership.value ||
    selectedColabType.value ||
    selectedInstType.value ||
    onlyValidAgreement.value
  )
})

// Partners filtrados (solo retorna resultados si hay al menos un filtro seleccionado)
const filteredPartners = computed(() => {
  if (!hasActiveFilters.value) return []

  return enrichedPartners.value.filter(p => {
    const matchesClassification = !selectedClassification.value || p.classification_id === Number(selectedClassification.value)
    const matchesPartnership = !selectedPartnership.value || p.partnership_type === Number(selectedPartnership.value)
    const matchesColabType = !selectedColabType.value || p.colab_type_id === Number(selectedColabType.value)
    const matchesInstType = !selectedInstType.value || p.institution_type_id === Number(selectedInstType.value)
    const matchesValid = !onlyValidAgreement.value || p.valid_agreement === true

    return (
      matchesClassification &&
      matchesPartnership &&
      matchesColabType &&
      matchesInstType &&
      matchesValid
    )
  })
})

const resetFilters = () => {
  selectedClassification.value = ''
  selectedPartnership.value = ''
  selectedColabType.value = ''
  selectedInstType.value = ''
  onlyValidAgreement.value = false
  selectedNode.value = null
}

// Referencia al contenedor HTML y a la instancia de Cytoscape
const cyContainer = ref(null)
let cy = null

// Construcción de elementos (Solo Nodos y Aristas, sin encuadres/clusters)
const buildGraphElements = () => {
  const elements = []
  const visibleIds = new Set(['inst-0'])

  // 1. Nodo Central: Nuestra Institución
  elements.push({
    data: {
      id: 'inst-0',
      label: 'FIU FRONTERA',
      isCore: true,
      color: '#0f172a',
      size: 68
    }
  })

  // 2. Nodos de Partners filtrados
  filteredPartners.value.forEach(p => {
    visibleIds.add(p.id)
    const dynamicSize = Math.min(60, Math.max(34, 34 + (p.colaboration_total / 2500000)))

    elements.push({
      data: {
        id: p.id,
        label: p.institution_name,
        color: p.color,
        size: dynamicSize,
        raw: p
      }
    })
  })

  // 3. Aristas (Relaciones limpias, sin texto)
  const connectedToCore = new Set()

  relationsRaw.forEach((rel, idx) => {
    if (visibleIds.has(rel.source) && visibleIds.has(rel.target)) {
      if (rel.source === 'inst-0') connectedToCore.add(rel.target)
      if (rel.target === 'inst-0') connectedToCore.add(rel.source)

      elements.push({
        data: {
          id: `edge-${idx}`,
          source: rel.source,
          target: rel.target,
          isDirectCore: rel.source === 'inst-0' || rel.target === 'inst-0'
        }
      })
    }
  })

  // Enlace automático a FIU Frontera si no existe en relaciones.json
  filteredPartners.value.forEach(p => {
    if (!connectedToCore.has(p.id)) {
      elements.push({
        data: {
          id: `auto-edge-${p.id}`,
          source: 'inst-0',
          target: p.id,
          isDirectCore: true
        }
      })
    }
  })

  return elements
}

// Renderizar o destruir el grafo según los filtros activos
const renderGraph = async () => {
  if (cy) {
    cy.destroy()
    cy = null
  }

  // Si no hay filtros activos o no hay resultados, no renderizamos Cytoscape
  if (!hasActiveFilters.value || filteredPartners.value.length === 0) {
    selectedNode.value = null
    return
  }

  // Esperamos a que Vue monte el div ref="cyContainer" en el DOM
  await nextTick()
  if (!cyContainer.value) return

  cy = cytoscape({
    container: cyContainer.value,
    elements: buildGraphElements(),
    style: [
      // Estilo de los Nodos Partners
      {
        selector: 'node',
        style: {
          'background-color': 'data(color)',
          'label': 'data(label)',
          'width': 'data(size)',
          'height': 'data(size)',
          'color': '#1e293b',
          'font-size': '11px',
          'font-weight': '600',
          'text-valign': 'bottom',
          'text-margin-y': 6,
          'text-wrap': 'wrap',
          'text-max-width': '110px',
          'border-width': 2.5,
          'border-color': '#ffffff'
        }
      },
      // Estilo especial Nodo Central (FIU Frontera)
      {
        selector: 'node[?isCore]',
        style: {
          'background-color': '#0f172a',
          'border-width': 4,
          'border-color': '#6366f1',
          'font-size': '12px',
          'font-weight': '800',
          'color': '#0f172a'
        }
      },
      // Nodo seleccionado
      {
        selector: 'node:selected',
        style: {
          'border-width': 4,
          'border-color': '#f59e0b'
        }
      },
      // Estilo de las Líneas / Relaciones (Limpias, sin texto)
      {
        selector: 'edge',
        style: {
          'width': 1.8,
          'line-color': '#cbd5e1',
          'target-arrow-color': '#94a3b8',
          'target-arrow-shape': 'triangle',
          'curve-style': 'bezier'
        }
      },
      // Líneas conectadas directamente a FIU Frontera
      {
        selector: 'edge[?isDirectCore]',
        style: {
          'line-color': '#a5b4fc',
          'target-arrow-color': '#6366f1',
          'width': 2.2
        }
      }
    ],
    layout: {
      name: 'cose',
      animate: true,
      animationDuration: 450,
      nodeRepulsion: 7500,
      idealEdgeLength: 110,
      padding: 40
    }
  })

  // Evento al hacer clic en un nodo
  cy.on('tap', 'node', (evt) => {
    const nodeData = evt.target.data()
    if (nodeData.isCore) {
      selectedNode.value = {
        institution_name: 'FIU FRONTERA',
        classification_name: 'Nodo Central',
        agreement_details: 'Institución articuladora de la red de innovación y vinculación.',
        isCore: true
      }
    } else {
      selectedNode.value = nodeData.raw
    }
  })

  // Cerrar panel al hacer clic en el fondo vacío
  cy.on('tap', (evt) => {
    if (evt.target === cy) {
      selectedNode.value = null
    }
  })
}

const formatCurrency = (amount) => {
  return new Intl.NumberFormat('es-CL', {
    style: 'currency',
    currency: 'CLP',
    maximumFractionDigits: 0
  }).format(amount || 0)
}

const resetView = () => {
  if (cy) {
    cy.fit(null, 40)
  }
}

onMounted(() => {
  const saved = localStorage.getItem(STORAGE_KEY)
  partnersList.value = saved ? JSON.parse(saved) : [...partnersRaw]
  renderGraph()
})

watch(filteredPartners, () => {
  renderGraph()
})

onBeforeUnmount(() => {
  if (cy) cy.destroy()
})
</script>

<template>
  <div class="w-full px-6 py-6 font-sans text-slate-800 flex flex-col gap-5">
    <!-- Encabezado -->
    <header class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-4">
      <div>
        <h2 class="text-2xl font-bold text-slate-900">Partner Radar</h2>
        <p class="text-sm text-slate-500 mt-1">
          <template v-if="hasActiveFilters">
            Visualizando <span class="font-semibold text-slate-700">{{ filteredPartners.length }}</span> nodos conectados a FIU Frontera
          </template>
          <template v-else>
            Selecciona al menos un filtro para generar la red de nodos
          </template>
        </p>
      </div>

      <div class="flex items-center gap-2.5">
        <button
          v-if="hasActiveFilters"
          @click="resetFilters"
          class="px-4 py-2 text-sm font-medium text-slate-700 bg-white border border-slate-300 rounded-lg hover:bg-slate-100 transition-colors cursor-pointer"
        >
          Limpiar filtros
        </button>

        <button
          v-if="hasActiveFilters && filteredPartners.length > 0"
          @click="resetView"
          class="px-4 py-2 text-sm font-medium text-slate-700 bg-white border border-slate-300 rounded-lg hover:bg-slate-100 transition-colors cursor-pointer"
        >
          Centrar Grafo
        </button>
      </div>
    </header>

    <!-- Barra de Filtros -->
    <section class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-5 gap-4 bg-white p-4 rounded-xl border border-slate-200">
      <!-- Filtro Clasificación -->
      <div class="flex flex-col gap-1.5">
        <label class="text-xs font-semibold text-slate-600 uppercase tracking-wider">Clasificación</label>
        <select
          v-model="selectedClassification"
          class="w-full px-3 py-2 text-sm bg-white border border-slate-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-indigo-500"
        >
          <option value="">Seleccionar...</option>
          <option v-for="c in uniqueClassifications" :key="c.classification_id" :value="c.classification_id">
            {{ c.name }}
          </option>
        </select>
      </div>

      <!-- Filtro Alianza -->
      <div class="flex flex-col gap-1.5">
        <label class="text-xs font-semibold text-slate-600 uppercase tracking-wider">Tipo de Alianza</label>
        <select
          v-model="selectedPartnership"
          class="w-full px-3 py-2 text-sm bg-white border border-slate-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-indigo-500"
        >
          <option value="">Seleccionar...</option>
          <option v-for="p in partnershipTypesRaw" :key="p.partnership_id" :value="p.partnership_id">
            {{ p.name }}
          </option>
        </select>
      </div>

      <!-- Filtro Tipo Institución -->
      <div class="flex flex-col gap-1.5">
        <label class="text-xs font-semibold text-slate-600 uppercase tracking-wider">Tipo Institución</label>
        <select
          v-model="selectedInstType"
          class="w-full px-3 py-2 text-sm bg-white border border-slate-300 rounded-lg capitalize focus:outline-none focus:ring-2 focus:ring-indigo-500"
        >
          <option value="">Seleccionar...</option>
          <option v-for="t in institutionTypesRaw" :key="t.institution_type_id" :value="t.institution_type_id">
            {{ t.tipo }}
          </option>
        </select>
      </div>

      <!-- Filtro Alcance -->
      <div class="flex flex-col gap-1.5">
        <label class="text-xs font-semibold text-slate-600 uppercase tracking-wider">Alcance</label>
        <select
          v-model="selectedColabType"
          class="w-full px-3 py-2 text-sm bg-white border border-slate-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-indigo-500"
        >
          <option value="">Seleccionar...</option>
          <option v-for="ct in colabTypesRaw" :key="ct.colab_type_id" :value="ct.colab_type_id">
            {{ ct.name }}
          </option>
        </select>
      </div>

      <!-- Checkbox vigencia -->
      <div class="flex items-end pb-2">
        <label class="inline-flex items-center gap-2 text-sm font-medium text-slate-700 cursor-pointer select-none">
          <input type="checkbox" v-model="onlyValidAgreement" class="w-4 h-4 text-indigo-600 rounded" />
          Solo convenios vigentes
        </label>
      </div>
    </section>

    <!-- Contenedor Principal del Grafo -->
    <div class="relative w-full h-[620px] bg-white border border-slate-200 rounded-xl shadow-xs overflow-hidden flex items-center justify-center">
      <!-- Estado 1: Sin filtros aplicados (No se renderiza el grafo) -->
      <div v-if="!hasActiveFilters" class="text-center max-w-md px-6">
        <div class="mx-auto w-12 h-12 rounded-full bg-indigo-50 text-indigo-600 flex items-center justify-center mb-3">
          <svg class="w-6 h-6" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="1.8">
            <path stroke-linecap="round" stroke-linejoin="round" d="M12 3c2.755 0 5.455.232 8.083.678.533.09.917.556.917 1.096v1.044a2.25 2.25 0 0 1-.659 1.591l-5.432 5.432a2.25 2.25 0 0 0-.659 1.591v2.927a2.25 2.25 0 0 1-1.244 2.013L9.75 21v-6.568a2.25 2.25 0 0 0-.659-1.591L3.659 7.409A2.25 2.25 0 0 1 3 5.818V4.774c0-.54.384-1.006.917-1.096A48.32 48.32 0 0 1 12 3Z" />
          </svg>
        </div>
        <h3 class="text-base font-semibold text-slate-900">Aplica un filtro para visualizar el radar</h3>
        <p class="text-sm text-slate-500 mt-1">
          Selecciona una clasificación, tipo de alianza, alcance o estado de convenio en la barra superior para desplegar las conexiones con FIU Frontera.
        </p>
      </div>

      <!-- Estado 2: Filtros aplicados pero sin coincidencias -->
      <div v-else-if="filteredPartners.length === 0" class="text-center max-w-md px-6">
        <h3 class="text-base font-semibold text-slate-900">Sin resultados para esta combinación</h3>
        <p class="text-sm text-slate-500 mt-1">
          No hay instituciones que cumplan con los filtros seleccionados. Prueba limpiando o cambiando algún criterio.
        </p>
      </div>

      <!-- Estado 3: Lienzo Cytoscape activo -->
      <div v-else ref="cyContainer" class="w-full h-full"></div>

      <!-- Panel Flotante de Información del Nodo Seleccionado -->
      <aside
        v-if="selectedNode"
        class="absolute top-4 right-4 w-80 bg-white/95 backdrop-blur-xs border border-slate-200 rounded-xl shadow-lg p-5 z-10"
      >
        <div class="flex items-start justify-between gap-2">
          <span class="inline-flex items-center px-2.5 py-0.5 rounded-full text-xs font-semibold bg-indigo-50 text-indigo-700">
            {{ selectedNode.classification_name }}
          </span>
          <button
            @click="selectedNode = null"
            class="text-slate-400 hover:text-slate-700 cursor-pointer"
          >
            ✕
          </button>
        </div>

        <h3 class="text-base font-bold text-slate-900 mt-2">{{ selectedNode.institution_name }}</h3>
        <p v-if="selectedNode.agreement_details" class="text-xs text-slate-600 mt-1.5 leading-relaxed">
          {{ selectedNode.agreement_details }}
        </p>

        <div v-if="!selectedNode.isCore" class="mt-4 pt-3 border-t border-slate-200 space-y-2 text-xs">
          <div class="flex justify-between">
            <span class="text-slate-500">Alianza Principal:</span>
            <span class="font-semibold text-slate-800">{{ selectedNode.partnership_name }}</span>
          </div>
          <div class="flex justify-between">
            <span class="text-slate-500">Tipo / Alcance:</span>
            <span class="font-medium text-slate-800 capitalize">
              {{ selectedNode.institution_type_name }} · {{ selectedNode.colab_type_name }}
            </span>
          </div>
          <div class="flex justify-between">
            <span class="text-slate-500">Monto Colaboración:</span>
            <span class="font-bold text-slate-900">{{ formatCurrency(selectedNode.colaboration_total) }}</span>
          </div>
          <div class="flex justify-between items-center">
            <span class="text-slate-500">Estado Convenio:</span>
            <span
              :class="[
                'px-2 py-0.5 rounded font-semibold',
                selectedNode.valid_agreement ? 'bg-emerald-50 text-emerald-700' : 'bg-rose-50 text-rose-700'
              ]"
            >
              {{ selectedNode.valid_agreement ? 'Vigente' : 'Inactivo' }}
            </span>
          </div>

          <div class="pt-2 border-t border-slate-100">
            <p class="text-slate-400 uppercase font-semibold text-[10px]">Contacto</p>
            <p class="font-semibold text-slate-800 mt-0.5">{{ selectedNode.contact_name }}</p>
            <p class="text-slate-500">{{ selectedNode.position }}</p>
            <p class="text-indigo-600">{{ selectedNode.email }}</p>
          </div>
        </div>
      </aside>
    </div>
  </div>
</template>