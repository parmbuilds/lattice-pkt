<script setup lang="ts">
import { ref } from 'vue'
import { api, setCsrfToken } from '../api'
import { refresh, useAction } from '../session'
import StatusMessage from './StatusMessage.vue'

// One h1 per page: a standalone page makes this the h1, while the invite page keeps it an h2.
const props = withDefaults(defineProps<{ level?: 1 | 2 }>(), { level: 2 })
const emit = defineEmits<{ done: [] }>()
const { message, run, say } = useAction()
const name = ref('')
const email = ref('')
const password = ref('')

// Checked here as well as on the server, so a blank or over-long name says what to fix (R8).
async function submit() {
  const wanted = name.value.trim()
  if (!wanted) return say('Enter your name.')
  if (wanted.length > 100) return say('Keep your name to 100 characters or fewer.')
  const ok = await run(async () => {
    await api('/api/auth/signup', 'POST', { email: email.value, password: password.value, name: wanted })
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
    <component :is="`h${props.level}`" :tabindex="props.level === 1 ? -1 : undefined">Create an account</component>
    <label class="field">
      Name
      <input v-model="name" class="input" required maxlength="100" autocomplete="name" />
    </label>
    <label class="field">
      Email
      <input v-model="email" class="input" type="email" autocomplete="username" required />
    </label>
    <label class="field">
      Password (8 or more characters)
      <input
        v-model="password"
        class="input"
        type="password"
        autocomplete="new-password"
        required
        minlength="8"
        maxlength="256"
      />
    </label>
    <button class="btn btn-primary w-full" type="submit">Create account</button>
    <StatusMessage :text="message" />
  </form>
</template>
