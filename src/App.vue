<template>
  <div>
    <!-- Bootstrap Navbar -->
    <nav class="navbar navbar-expand-lg navbar-dark bg-dark px-3 shadow-sm">
      <RouterLink class="navbar-brand" to="/">
        <i class="bi bi-mortarboard-fill me-2"></i>my-study
      </RouterLink>
      <button
        class="navbar-toggler"
        type="button"
        data-bs-toggle="collapse"
        data-bs-target="#mainNav"
        aria-controls="mainNav"
        aria-expanded="false"
        aria-label="Toggle navigation"
      >
        <span class="navbar-toggler-icon"></span>
      </button>
      <div class="collapse navbar-collapse" id="mainNav">
        <ul class="navbar-nav ms-auto">
          <li class="nav-item">
            <RouterLink class="nav-link" to="/" exact-active-class="active">
              <i class="bi bi-house-fill me-1"></i>Home
            </RouterLink>
          </li>
          <li class="nav-item">
            <RouterLink class="nav-link" to="/tasks" active-class="active">
              <i class="bi bi-list-task me-1"></i>Tasks
            </RouterLink>
          </li>
          <li class="nav-item">
            <RouterLink class="nav-link" to="/units" active-class="active">
              <i class="bi bi-book-fill me-1"></i>Units
            </RouterLink>
          </li>
        </ul>
      </div>
    </nav>

    <!-- Page content -->
    <div class="container py-4">
      <RouterView />
    </div>
  </div>
</template>

<script setup>
import { RouterLink, RouterView } from 'vue-router'
</script>
