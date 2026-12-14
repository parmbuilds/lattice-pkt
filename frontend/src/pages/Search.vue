<script setup lang="ts">
import { computed, ref, watch } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import LoadState from '../components/LoadState.vue'
import PageHeader from '../components/PageHeader.vue'
import Snippet from '../components/Snippet.vue'
import { me, useLoad, useWorkspace, when } from '../session'

type Result = {
  version_id: string
  document_id: string
  title: string
  rank: number
  snippet: string
  approved_at: string
  approved_by: string | null
  spans: { start: number; end: number; sha256: string }[]
  retrieval: 'lexical' | 'hybrid'
}

const modes = { lexical: 'Keyword search', hybrid: 'Keyword and meaning search' }

const w = useWorkspace()
const route = useRoute()
const router = useRouter()
// The query lives in the URL, so a reload or Back keeps the results on screen (R12).
const q = computed(() => (typeof route.query.q === 'string' ? route.query.q.trim() : ''))
const query = ref(q.value)
watch(q, (value) => (query.value = value))

const submitted = computed(() => (q.value ? q.value : null))
const results = useLoad<{ results: Result[] }>(() =>
  submitted.value === null ? null : `${w.base}/search?${new URLSearchParams({ q: submitted.value })}`,
)

async function submit() {
  const next = query.value.trim()
  // The same query again re-runs it; a new one waits for the route, which reloads the results.
  if (next === q.value) return results.reload()
  // An empty box clears the earlier results instead of silently leaving them on screen.
  await router.push({ query: next ? { q: next } : {} })
}
</script>

<template>
  <PageHeader
    title="Search"
    :lede="`Searches the approved documents ${me?.user.name ?? 'you'} can retrieve. Agents using your token get exactly these results.`"
  />
  <form role="search" class="mb-6 flex max-w-3xl items-end gap-2" @submit.prevent="submit">
    <label class="field flex-1">
      Search approved documents
      <input v-model="query" class="input min-h-10 text-base" type="search" />
    </label>
    <button type="submit" class="btn btn-primary min-h-10 px-5">Search</button>
  </form>

  <div aria-live="polite" class="max-w-3xl">
    <p v-if="submitted === null" class="text-graphite">Type a few words to search the approved documents you can retrieve.</p>
    <LoadState
      v-else
      :load="results"
      :empty="!results.data?.results.length"
      empty-text="No approved documents you can retrieve match."
    />
    <template v-if="results.data?.results.length">
      <p class="mb-2 text-sm text-graphite">
        {{ results.data.results.length }} {{ results.data.results.length === 1 ? 'result' : 'results' }} for “{{ submitted }}” ·
        {{ modes[results.data.results[0].retrieval] }}
      </p>
      <ol class="sheet divide-y divide-rule">
        <li v-for="r in results.data.results" :key="r.version_id" class="px-5 py-4">
          <!-- The link opens the version that matched, which is the approved one even when a draft exists. -->
          <RouterLink
            :to="`/w/${w.workspaceId}/documents/${r.document_id}?version=${r.version_id}`"
            class="font-medium"
          >
            {{ r.title }}
          </RouterLink>
          <p class="mt-1 max-w-[75ch] text-graphite"><Snippet :text="r.snippet" /></p>
          <p class="mt-2 flex flex-wrap items-center gap-2 text-sm text-muted">
            <span class="stamp stamp-approved">Approved</span>
            <span>{{ when(r.approved_at) }}{{ r.approved_by ? `, approved by ${r.approved_by}` : '' }}</span>
          </p>
        </li>
      </ol>
    </template>
  </div>
</template>
