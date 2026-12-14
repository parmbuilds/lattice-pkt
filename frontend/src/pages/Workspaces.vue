<script setup lang="ts">
import { computed, ref } from 'vue'
import { useRouter } from 'vue-router'
import { api } from '../api'
import PageHeader from '../components/PageHeader.vue'
import StatusMessage from '../components/StatusMessage.vue'
import TopBar from '../components/TopBar.vue'
import { duplicateNames, me, refresh, shortId, useAction } from '../session'

const router = useRouter()
const { message, run, say } = useAction()
const name = ref('')

// Two workspaces can share a name, so show the short id whenever names repeat (R8).
const duplicates = computed(() => duplicateNames(me.value?.memberships ?? []))
const label = (name: string, id: string) => (duplicates.value.has(name) ? `${name} (${shortId(id)})` : name)

async function create() {
  const wanted = name.value.trim()
  if (!wanted) return say('Enter a workspace name.')
  let id = ''
  const ok = await run(async () => {
    id = (await api<{ id: string }>('/api/workspaces', 'POST', { name: wanted })).id
  })
  if (ok) {
    await refresh()
    await router.push(`/w/${id}/documents`)
  }
}
</script>

<template>
  <TopBar />
  <main class="mx-auto max-w-4xl px-5 py-8 md:px-10">
    <PageHeader title="Your workspaces" lede="Everything belongs to a workspace, and nothing crosses a workspace boundary." />
    <div class="grid gap-8 md:grid-cols-[minmax(0,1fr)_18rem]">
      <section aria-label="Workspaces">
        <table v-if="me?.memberships.length" class="register sheet">
          <thead>
            <tr>
              <th>Workspace</th>
              <th>Your role</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="m in me.memberships" :key="m.workspace_id">
              <td>
                <RouterLink :to="`/w/${m.workspace_id}/documents`" class="font-medium">
                  {{ label(m.workspace_name, m.workspace_id) }}
                </RouterLink>
              </td>
              <td class="capitalize">{{ m.role }}</td>
            </tr>
          </tbody>
        </table>
        <p v-else class="text-graphite">You are not in any workspace yet. Create one, or open an invite link.</p>
      </section>
      <form class="sheet grid content-start gap-4 p-5" @submit.prevent="create">
        <h2>Create a workspace</h2>
        <label class="field">
          Workspace name
          <input v-model="name" class="input" />
        </label>
        <button type="submit" class="btn btn-primary">Create workspace</button>
        <StatusMessage :text="message" />
      </form>
    </div>
  </main>
</template>
