<template>
  <div>
    <!-- Page heading -->
    <div class="mb-4">
      <h2 class="fw-bold"><i class="bi bi-book-fill me-2 text-primary"></i>Units</h2>
      <p class="text-muted mb-0">{{ units.length }} units across {{ unitTypes.length }} streams</p>
    </div>

    <!-- Filter buttons -->
    <div class="mb-3 d-flex flex-wrap gap-2">
      <button
        v-for="type in ['All', ...unitTypes]"
        :key="type"
        class="btn btn-sm"
        :class="activeFilter === type ? 'btn-primary' : 'btn-outline-secondary'"
        @click="activeFilter = type"
      >
        <i class="bi me-1" :class="typeIcon(type)"></i>
        {{ type }}
        <span class="badge ms-1" :class="activeFilter === type ? 'bg-white text-primary' : 'bg-secondary'">
          {{ type === 'All' ? units.length : units.filter(u => u.type === type).length }}
        </span>
      </button>
    </div>

    <!-- Units table -->
    <div class="card rounded-3 overflow-hidden">
      <div class="table-responsive">
        <table class="table table-hover mb-0">
          <thead>
            <tr>
              <th scope="col">Code</th>
              <th scope="col">Unit Name</th>
              <th scope="col" class="text-center">Credit Points</th>
              <th scope="col">Stream</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="unit in filteredUnits" :key="unit.code">
              <td>
                <span class="badge bg-secondary text-white code-mono">{{ unit.code }}</span>
              </td>
              <td class="fw-medium">{{ unit.desc }}</td>
              <td class="text-center fw-semibold">{{ unit.cp }}</td>
              <td>
                <span class="badge rounded-pill" :class="typeBadge(unit.type)">
                  <i class="bi me-1" :class="typeIcon(unit.type)"></i>{{ unit.type }}
                </span>
              </td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'
import units from '../data/units.json'

const activeFilter = ref('All')

const unitTypes = computed(() => [...new Set(units.map(u => u.type))])

const filteredUnits = computed(() =>
  activeFilter.value === 'All'
    ? units
    : units.filter(u => u.type === activeFilter.value)
)

function typeBadge(type) {
  const map = {
    'Core':                 'bg-primary',
    'Software Development': 'bg-success',
    'Systems Analysis':     'bg-purple',
  }
  return map[type] ?? 'bg-secondary'
}

function typeIcon(type) {
  const map = {
    'All':                  'bi-grid-fill',
    'Core':                 'bi-star-fill',
    'Software Development': 'bi-code-slash',
    'Systems Analysis':     'bi-diagram-3-fill',
  }
  return map[type] ?? 'bi-tag-fill'
}
</script>

<style scoped>
.bg-purple {
  background-color: #6f42c1 !important;
  color: #fff;
}
</style>
