<script setup lang="ts">
import { computed, reactive, ref } from 'vue'
import { NOT_FOUND } from '../api'
import LoadState from '../components/LoadState.vue'
import PageHeader from '../components/PageHeader.vue'
import StatusMessage from '../components/StatusMessage.vue'
import Stamp from '../components/Stamp.vue'
import { shortId, useLoad, useWorkspace, when } from '../session'

type AuditEvent = {
  id: number
  occurred_at: string
  actor_user_id: string | null
  channel: string
  token_id: string | null
  action: string
  outcome: 'allow' | 'deny'
  rule_id: string
  inputs: unknown
  document_id: string | null
  version_id: string | null
  returned_version_ids: string[]
  detail: unknown
}

type Actor = { user_id: string; name: string; current: boolean }

const w = useWorkspace()
const filters = reactive({ user_id: '', action: '', outcome: '', limit: '100' })
const query = ref('')
const events = useLoad<{ events: AuditEvent[]; actors: Actor[]; actions: string[] }>(() =>
  w.manager ? `${w.base}/audit?${query.value}` : null,
)
// Every person in the trail, so people who have left still have a name and can be filtered on.
const actors = computed(() => events.data?.actors ?? [])
const names = computed(() => new Map(actors.value.map((a) => [a.user_id, a.current ? a.name : `${a.name} (removed)`])))

function submit() {
  const next = new URLSearchParams(Object.entries(filters).filter(([, v]) => v)).toString()
  if (next === query.value) events.reload()
  query.value = next
}

// Codes are for the log, not for the manager reading it: `manage_groups.manager` becomes readable text with
// the raw code kept in a tooltip (R8).
const readable = (code: string) => code.replaceAll('_', ' ')
const json = (v: unknown) => JSON.stringify(v, null, 2)

// Reads are allowed by policy and dominate the trail, so they start hidden, with the count still shown.
const READS = new Set(['retrieve', 'search', 'view_roster'])
const hideReads = ref(true)
const all = computed(() => events.data?.events ?? [])
const visible = computed(() => (hideReads.value ? all.value.filter((e) => !READS.has(e.action)) : all.value))
const readsHidden = computed(() => all.value.length - visible.value.length)

const idKinds: Record<string, string> = {
  user_id: 'person',
  target_user_id: 'person',
  new_author_id: 'person',
  group_id: 'group',
  entity_id: 'entity',
  conversation_id: 'conversation',
  provider_id: 'provider',
  invite_id: 'invite',
  token_id: 'token',
  document_id: 'doc',
  version_id: 'ver',
}
const keyText = (key: string) => key.replaceAll('_', ' ')
function valueText(key: string, value: unknown): string {
  if (typeof value === 'string') {
    if (key === 'op') return value.replaceAll('_', ' ')
    const kind = idKinds[key]
    if (kind) return `${kind} ${key === 'user_id' || key.endsWith('_user_id') || key === 'new_author_id' ? (names.value.get(value) ?? shortId(value)) : shortId(value)}`
    return value
  }
  if (Array.isArray(value)) return value.length ? value.map(String).join(', ') : '—'
  if (value && typeof value === 'object') return JSON.stringify(value)
  return String(value)
}
// What the event was about, without the JSON: the operation, the words searched for, who was named.
function target(e: AuditEvent) {
  const detail = e.detail
  if (!detail || typeof detail !== 'object' || Array.isArray(detail)) return []
  return Object.entries(detail as Record<string, unknown>)
    .filter(([, value]) => value !== null && value !== undefined && value !== '')
    .map(([key, value]) => ({ key: keyText(key), text: valueText(key, value), raw: typeof value === 'string' ? value : undefined }))
}
</script>

<template>
  <PageHeader
    title="Audit trail"
    lede="Every decision, allowed or denied, from the web and from agents. Denials show here with their rule; to the requester they look like a missing document."
  />

  <StatusMessage v-if="!w.manager" :text="NOT_FOUND" />
  <form v-if="w.manager" class="mb-5 flex flex-wrap items-end gap-3" @submit.prevent="submit">
    <label class="field">
      Person
      <select v-model="filters.user_id" class="input min-w-40">
        <option value="">Anyone</option>
        <option v-for="a in actors" :key="a.user_id" :value="a.user_id">{{ names.get(a.user_id) }}</option>
      </select>
    </label>
    <label class="field">
      Action
      <select v-model="filters.action" class="input min-w-44">
        <option value="">Any action</option>
        <option v-for="a in events.data?.actions ?? []" :key="a" :value="a">{{ readable(a) }}</option>
      </select>
    </label>
    <label class="field">
      Outcome
      <select v-model="filters.outcome" class="input">
        <option value="">Any</option>
        <option value="allow">allow</option>
        <option value="deny">deny</option>
      </select>
    </label>
    <label class="field">
      Limit
      <input v-model="filters.limit" class="input w-24" type="number" min="1" max="500" />
    </label>
    <button type="submit" class="btn btn-primary min-h-9">Filter</button>
  </form>

  <div v-if="w.manager" aria-live="polite">
    <LoadState
      :load="events"
      :empty="!visible.length"
      :empty-text="
        all.length ? 'Only searches and roster reads matched. Clear the checkbox to see them.' : 'No audit events match.'
      "
    />
  </div>
  <div v-if="w.manager && all.length" class="mb-3 flex flex-wrap items-center gap-3 text-sm">
    <label class="flex items-center gap-2">
      <input v-model="hideReads" type="checkbox" />
      Hide searches and roster reads
    </label>
    <span class="text-muted">
      {{ readsHidden ? `${readsHidden} hidden.` : `Showing all ${all.length}.` }}
    </span>
  </div>
  <div v-if="w.manager && visible.length" class="sheet scroll-x">
    <p class="px-3 pt-2 text-xs text-muted sm:hidden">Scroll sideways to see every column.</p>
    <table class="register">
      <thead>
        <tr>
          <th>When</th>
          <th>Who</th>
          <th>Channel</th>
          <th>Action</th>
          <th>Outcome</th>
          <th>Rule</th>
          <th>Target</th>
          <th>Record</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="e in visible" :key="e.id">
          <td class="text-sm whitespace-nowrap">{{ when(e.occurred_at) }}</td>
          <td class="whitespace-nowrap">{{ e.actor_user_id ? (names.get(e.actor_user_id) ?? e.actor_user_id) : '—' }}</td>
          <td class="text-sm">
            {{ e.channel }}
            <code v-if="e.token_id" class="block text-muted" :title="e.token_id">token {{ shortId(e.token_id) }}</code>
          </td>
          <td><code :title="e.action">{{ readable(e.action) }}</code></td>
          <td><Stamp :kind="e.outcome">{{ e.outcome }}</Stamp></td>
          <td>
            <span class="text-sm text-graphite" :title="e.rule_id">{{ readable(e.rule_id) }}</span>
          </td>
          <td class="text-sm">
            <ul v-if="target(e).length" class="grid gap-0.5">
              <li v-for="t in target(e)" :key="t.key">
                <span class="text-muted">{{ t.key }}</span>
                <span :title="t.raw">{{ t.text }}</span>
              </li>
            </ul>
            <code v-if="e.document_id" class="block" :title="e.document_id">doc {{ shortId(e.document_id) }}</code>
            <code v-if="e.version_id" class="block" :title="e.version_id">ver {{ shortId(e.version_id) }}</code>
            <span v-if="e.returned_version_ids.length" class="block">
              Returned {{ e.returned_version_ids.length }}:
              <code v-for="v in e.returned_version_ids" :key="v" class="mr-1" :title="v">{{ shortId(v) }}</code>
            </span>
          </td>
          <td class="min-w-48">
            <details v-if="e.inputs != null || e.detail != null">
              <summary class="cursor-pointer text-sm text-blueline">Inputs and detail</summary>
              <template v-if="e.inputs != null">
                <h3 class="mt-2 text-xs tracking-wide text-muted uppercase">Inputs</h3>
                <pre class="text-xs text-graphite">{{ json(e.inputs) }}</pre>
              </template>
              <template v-if="e.detail != null">
                <h3 class="mt-2 text-xs tracking-wide text-muted uppercase">Detail</h3>
                <pre class="text-xs text-graphite">{{ json(e.detail) }}</pre>
              </template>
            </details>
            <span v-else class="text-sm text-muted">Nothing beyond the row.</span>
          </td>
        </tr>
      </tbody>
    </table>
  </div>
</template>
