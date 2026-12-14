<script setup lang="ts">
import { useRoute, useRouter } from 'vue-router'
import AuthFrame from '../components/AuthFrame.vue'
import SignInForm from '../components/SignInForm.vue'
import SignUpForm from '../components/SignUpForm.vue'
import { homePath } from '../session'

defineProps<{ mode: 'signin' | 'signup' }>()
const route = useRoute()
const router = useRouter()

// A deep link survives sign-in: the guard records where the request was headed.
function done() {
  const redirect = route.query.redirect
  const target = typeof redirect === 'string' && redirect.startsWith('/') && !redirect.startsWith('//') ? redirect : homePath()
  return router.push(target)
}
</script>

<template>
  <AuthFrame>
    <template v-if="mode === 'signin'">
      <SignInForm :level="1" @done="done" />
      <p class="mt-6 text-sm text-graphite">New to Lattice? <RouterLink to="/signup">Create an account</RouterLink></p>
    </template>
    <template v-else>
      <SignUpForm :level="1" @done="done" />
      <p class="mt-6 text-sm text-graphite">Already have an account? <RouterLink to="/signin">Sign in</RouterLink></p>
    </template>
  </AuthFrame>
</template>
