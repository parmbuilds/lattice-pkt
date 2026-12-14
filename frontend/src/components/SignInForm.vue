<script setup lang="ts">
import { ref } from 'vue'
import { api, setCsrfToken } from '../api'
import { refresh, useAction } from '../session'
import StatusMessage from './StatusMessage.vue'

// One h1 per page: a standalone page makes this the h1, while the invite page keeps it an h2.
const props = withDefaults(defineProps<{ level?: 1 | 2 }>(), { level: 2 })
const emit = defineEmits<{ done: [] }>()
const { message, run } = useAction()
const email = ref('')
const password = ref('')

async function submit() {
  const ok = await run(async () => {
    const { csrf_token } = await api<{ csrf_token: string }>('/api/auth/signin', 'POST', {
      email: email.value,
      password: password.value,
    })
    setCsrfToken(csrf_token)
  })
  if (ok) {
    await refresh()
    emit('done')
  }
}
</script>

<template>
  <form class="grid gap-4" @submit.prevent="submit">
    <component :is="`h${props.level}`" :tabindex="props.level === 1 ? -1 : undefined">Sign in</component>
    <label class="field">
      Email
      <input v-model="email" class="input" type="email" autocomplete="username" required />
    </label>
    <label class="field">
      Password
      <input v-model="password" class="input" type="password" autocomplete="current-password" required />
    </label>
    <button class="btn btn-primary w-full" type="submit">Sign in</button>
    <StatusMessage :text="message" />
  </form>
</template>
