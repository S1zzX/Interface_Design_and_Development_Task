<template>
  <div>
    <!-- Page heading -->
    <div class="mb-4">
      <h2 class="fw-bold"><i class="bi bi-person-circle me-2 text-primary"></i>Home</h2>
      <p class="text-muted mb-0">Enter your details and pick a scene below.</p>
    </div>

    <div class="row g-4">
      <!-- Name card -->
      <div class="col-12">
        <div class="card rounded-3 p-4">
          <h5 class="card-title fw-semibold mb-3">
            <i class="bi bi-person-fill me-2 text-primary"></i>Your Name
          </h5>
          <div class="row g-3">
            <div class="col-sm-6">
              <label for="firstName" class="form-label fw-medium">First Name</label>
              <input
                id="firstName"
                v-model="firstName"
                type="text"
                class="form-control"
                placeholder="e.g. Jane"
              />
            </div>
            <div class="col-sm-6">
              <label for="lastName" class="form-label fw-medium">Last Name</label>
              <input
                id="lastName"
                v-model="lastName"
                type="text"
                class="form-control"
                placeholder="e.g. Smith"
              />
            </div>
          </div>

          <!-- Welcome message -->
          <div v-if="fullName" class="alert alert-primary d-flex align-items-center mt-3 mb-0" role="alert">
            <i class="bi bi-hand-wave-fill fs-5 me-2"></i>
            <div>Welcome, <strong>{{ fullName }}</strong>! Great to have you here.</div>
          </div>
        </div>
      </div>

      <!-- Scene picker card -->
      <div class="col-12">
        <div class="card rounded-3 p-4">
          <h5 class="card-title fw-semibold mb-3">
            <i class="bi bi-image-fill me-2 text-primary"></i>Choose a Scene
          </h5>

          <div class="d-flex gap-3 mb-4">
            <div class="form-check">
              <input
                class="form-check-input"
                type="radio"
                id="radioMountain"
                v-model="scene"
                value="mountain"
              />
              <label class="form-check-label fw-medium" for="radioMountain">
                <i class="bi bi-snow me-1"></i>Mountain
              </label>
            </div>
            <div class="form-check">
              <input
                class="form-check-input"
                type="radio"
                id="radioOcean"
                v-model="scene"
                value="ocean"
              />
              <label class="form-check-label fw-medium" for="radioOcean">
                <i class="bi bi-water me-1"></i>Ocean
              </label>
            </div>
          </div>

          <img :src="sceneImage" :alt="scene + ' scene'" class="scene-img shadow-sm" />
          <p class="text-muted small mt-2 mb-0">
            <i class="bi bi-geo-alt-fill me-1"></i>
            {{ scene === 'mountain' ? 'Mountain landscape' : 'Ocean beach' }}
          </p>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'
import mountainImg from '../assets/mountain.png'
import oceanImg from '../assets/ocean.png'

const firstName = ref('')
const lastName = ref('')
const scene = ref('mountain')

const fullName = computed(() => {
  const f = firstName.value.trim()
  const l = lastName.value.trim()
  if (f && l) return `${f} ${l}`
  if (f) return f
  return ''
})

const sceneImage = computed(() =>
  scene.value === 'mountain' ? mountainImg : oceanImg
)
</script>

<style scoped>
.scene-img {
  width: 100%;
  max-height: 320px;
  object-fit: cover;
  border-radius: 0.5rem;
}
</style>
