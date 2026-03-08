<template>
  <div>
    <!-- Page heading -->
    <div class="mb-4">
      <h2 class="fw-bold"><i class="bi bi-list-task me-2 text-primary"></i>Tasks</h2>
      <p class="text-muted mb-0">Post what's on your mind. Press Enter or click Post.</p>
    </div>

    <!-- Input card -->
    <div class="card rounded-3 p-4 mb-4">
      <div class="input-group">
        <span class="input-group-text bg-white">
          <i class="bi bi-pencil-fill text-primary"></i>
        </span>
        <input
          v-model="newPost"
          type="text"
          class="form-control"
          placeholder="What's happening?"
          @keyup.enter="addPost"
        />
        <button
          class="btn btn-primary px-4"
          @click="addPost"
          :disabled="!newPost.trim()"
        >
          <i class="bi bi-send-fill me-1"></i>Post
        </button>
      </div>
    </div>

    <!-- Empty state -->
    <div v-if="posts.length === 0" class="text-center text-muted py-5">
      <i class="bi bi-inbox fs-1 d-block mb-2"></i>
      <p class="mb-0">No posts yet. Share something!</p>
    </div>

    <!-- Post list -->
    <TransitionGroup name="list" tag="div" class="d-flex flex-column gap-3">
      <div
        v-for="(post, index) in posts"
        :key="post.id"
        class="card rounded-3 p-3 post-item"
      >
        <div class="d-flex justify-content-between align-items-start gap-3">
          <div class="flex-grow-1">
            <p class="mb-1 fw-medium">{{ post.message }}</p>
            <small class="text-muted">
              <i class="bi bi-clock me-1"></i>{{ post.timestamp }}
            </small>
          </div>
          <button
            class="btn btn-sm btn-outline-danger"
            @click="removePost(index)"
            title="Delete"
          >
            <i class="bi bi-trash3-fill"></i>
          </button>
        </div>
      </div>
    </TransitionGroup>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const newPost = ref('')
let nextId = 1
const posts = ref([])

function addPost() {
  const msg = newPost.value.trim()
  if (!msg) return
  posts.value.unshift({
    id: nextId++,
    message: msg,
    timestamp: new Date().toLocaleString(),
  })
  newPost.value = ''
}

function removePost(index) {
  posts.value.splice(index, 1)
}
</script>

<style scoped>
.list-enter-active { transition: all 0.3s ease; }
.list-leave-active { transition: all 0.25s ease; }
.list-enter-from  { opacity: 0; transform: translateY(-10px); }
.list-leave-to    { opacity: 0; transform: translateX(20px); }
.list-move        { transition: transform 0.3s ease; }
</style>
