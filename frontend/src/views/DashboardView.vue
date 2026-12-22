
<template>
  <div class="space-y-10 p-6">
    <header class="relative isolate overflow-hidden rounded-3xl border border-violet-500/20 bg-gradient-to-br from-indigo-950 via-slate-900 to-slate-950 p-8 shadow-2xl shadow-black/20 animate-fade-up sm:p-10">

      <div class="pointer-events-none absolute -right-20 -top-20 -z-10 h-72 w-72 rounded-full bg-violet-600/20 blur-3xl"></div>
      <div class="pointer-events-none absolute -bottom-32 left-1/3 -z-10 h-72 w-72 rounded-full bg-blue-500/10 blur-3xl"></div>

      <div class="flex items-center justify-between gap-6">

        <div>
          <div class="mb-5 inline-flex items-center gap-2 rounded-full border border-violet-400/20 bg-violet-400/10 px-3 py-1.5 text-xs font-bold tracking-widest text-violet-300">
            <span class="h-2 w-2 animate-pulse rounded-full bg-emerald-400"></span>
            WORKSPACE OVERVIEW
          </div>

          <h1 class="text-3xl font-extrabold tracking-tight text-white sm:text-4xl">
            Willkommen zurück,
            <span class="mt-1 block bg-gradient-to-r from-violet-300 via-indigo-300 to-blue-300 bg-clip-text text-transparent">
              {{ displayName }}
            </span>
          </h1>

          <p class="mt-4 max-w-xl text-sm leading-7 text-slate-400 sm:text-base">
            Behalte deine Projekte im Blick und bring deine Aufgaben voran.
          </p>

          <router-link
            to="/boards"
            class="mt-7 inline-flex items-center gap-2 rounded-xl bg-gradient-to-r from-violet-600 to-indigo-600 px-6 py-3 font-semibold text-white shadow-lg shadow-violet-900/30 transition-all duration-300 hover:-translate-y-1 hover:shadow-xl hover:shadow-violet-500/20"
          >
            Meine Boards
            <span class="transition-transform group-hover:translate-x-1">→</span>
          </router-link>
        </div>

        <div class="hidden h-36 w-36 shrink-0 items-center justify-center rounded-full border border-violet-400/20 bg-violet-500/10 text-7xl text-violet-300 shadow-[0_0_70px_rgba(139,92,246,0.15)] animate-float sm:flex">
          ✦
        </div>

      </div>
    </header>


    <!-- QUICK ACCESS -->
    <section class="animate-fade-up" style="animation-delay: 100ms">

      <div class="mb-5">
        <h2 class="text-xl font-bold text-white">Schnellzugriff</h2>
        <p class="mt-1 text-sm text-slate-400">
          Deine wichtigsten Bereiche
        </p>
      </div>

      <div class="grid grid-cols-1 gap-4 sm:grid-cols-2">

        <router-link
          to="/boards"
          class="group flex items-center gap-4 rounded-2xl border border-white/10 bg-slate-900/70 p-5 transition-all duration-300 hover:-translate-y-1 hover:border-violet-500/40 hover:bg-slate-800/80 hover:shadow-xl hover:shadow-violet-950/20"
        >
          <div class="flex h-14 w-14 shrink-0 items-center justify-center rounded-xl bg-violet-500/15 text-2xl text-violet-300 transition-transform duration-300 group-hover:scale-110">
            ▦
          </div>

          <div class="min-w-0 flex-1">
            <h3 class="font-bold text-white">Meine Boards</h3>
            <p class="mt-1 text-sm text-slate-400">
              Projekte und Aufgaben verwalten
            </p>
          </div>

          <span class="text-xl text-slate-500 transition-all duration-300 group-hover:translate-x-1 group-hover:text-violet-300">↗</span>
        </router-link>

        <div class="group flex items-center gap-4 rounded-2xl border border-white/10 bg-slate-900/70 p-5 transition-all duration-300 hover:-translate-y-1 hover:border-blue-500/40 hover:bg-slate-800/80">
          <div class="flex h-14 w-14 shrink-0 items-center justify-center rounded-xl bg-blue-500/15 text-2xl text-blue-300 transition-transform duration-300 group-hover:scale-110">
            ✓
          </div>

          <div class="min-w-0 flex-1">
            <h3 class="font-bold text-white">Alle Aufgaben</h3>
            <p class="mt-1 text-sm text-slate-400">
              {{ stats.total }} Aufgaben insgesamt
            </p>
          </div>

          <span class="text-xl text-slate-500">✦</span>
        </div>

      </div>
    </section>


    <!-- STATISTICS -->
    <section class="animate-fade-up" style="animation-delay: 200ms">

      <div class="mb-5 flex items-center justify-between gap-4">
        <div>
          <h2 class="text-xl font-bold text-white">Aufgaben-Übersicht</h2>
          <p class="mt-1 text-sm text-slate-400">
            Der aktuelle Stand deiner Aufgaben
          </p>
        </div>

        <span class="hidden items-center gap-2 rounded-full border border-emerald-500/20 bg-emerald-500/10 px-3 py-2 text-xs font-medium text-emerald-400 sm:inline-flex">
          <span class="h-2 w-2 rounded-full bg-emerald-400"></span>
          Live Übersicht
        </span>
      </div>

      <div class="grid grid-cols-1 gap-4 sm:grid-cols-2 xl:grid-cols-4">

        <!-- TOTAL -->
        <div class="group relative overflow-hidden rounded-2xl border border-violet-500/20 bg-slate-900/80 p-5 transition-all duration-300 hover:-translate-y-2 hover:border-violet-500/50 hover:shadow-xl hover:shadow-violet-950/20">
          <div class="absolute -right-10 -top-10 h-32 w-32 rounded-full bg-violet-500/10 blur-3xl transition-all group-hover:bg-violet-500/20"></div>

          <div class="relative flex items-center justify-between">
            <span class="text-xs font-bold tracking-widest text-slate-400">ALLE AUFGABEN</span>
            <span class="flex h-10 w-10 items-center justify-center rounded-xl bg-violet-500/15 text-xl text-violet-300">▦</span>
          </div>

          <strong class="relative mt-6 block text-4xl font-extrabold text-white">
            {{ stats.total }}
          </strong>

          <p class="relative mt-2 text-sm text-slate-400">Aufgaben insgesamt</p>

          <div class="relative mt-5 h-1.5 overflow-hidden rounded-full bg-white/5">
            <div class="h-full w-full rounded-full bg-violet-400"></div>
          </div>
        </div>


        <!-- TODO -->
        <div class="group relative overflow-hidden rounded-2xl border border-amber-500/20 bg-slate-900/80 p-5 transition-all duration-300 hover:-translate-y-2 hover:border-amber-500/50 hover:shadow-xl hover:shadow-amber-950/20">
          <div class="absolute -right-10 -top-10 h-32 w-32 rounded-full bg-amber-500/10 blur-3xl"></div>

          <div class="relative flex items-center justify-between">
            <span class="text-xs font-bold tracking-widest text-slate-400">GEPLANT</span>
            <span class="flex h-10 w-10 items-center justify-center rounded-xl bg-amber-500/15 text-xl text-amber-300">◷</span>
          </div>

          <strong class="relative mt-6 block text-4xl font-extrabold text-white">
            {{ stats.todo }}
          </strong>

          <p class="relative mt-2 text-sm text-slate-400">Noch zu erledigen</p>

          <div class="relative mt-5 h-1.5 overflow-hidden rounded-full bg-white/5">
            <div class="h-full rounded-full bg-amber-400 transition-all duration-700" :style="{ width: percentage(stats.todo) + '%' }"></div>
          </div>
        </div>


        <!-- IN PROGRESS -->
        <div class="group relative overflow-hidden rounded-2xl border border-blue-500/20 bg-slate-900/80 p-5 transition-all duration-300 hover:-translate-y-2 hover:border-blue-500/50 hover:shadow-xl hover:shadow-blue-950/20">
          <div class="absolute -right-10 -top-10 h-32 w-32 rounded-full bg-blue-500/10 blur-3xl"></div>

          <div class="relative flex items-center justify-between">
            <span class="text-xs font-bold tracking-widest text-slate-400">IN ARBEIT</span>
            <span class="flex h-10 w-10 items-center justify-center rounded-xl bg-blue-500/15 text-xl text-blue-300">↗</span>
          </div>

          <strong class="relative mt-6 block text-4xl font-extrabold text-white">
            {{ stats.inProgress }}
          </strong>

          <p class="relative mt-2 text-sm text-slate-400">Aktuell in Bearbeitung</p>

          <div class="relative mt-5 h-1.5 overflow-hidden rounded-full bg-white/5">
            <div class="h-full rounded-full bg-blue-400 transition-all duration-700" :style="{ width: percentage(stats.inProgress) + '%' }"></div>
          </div>
        </div>


        <!-- DONE -->
        <div class="group relative overflow-hidden rounded-2xl border border-emerald-500/20 bg-slate-900/80 p-5 transition-all duration-300 hover:-translate-y-2 hover:border-emerald-500/50 hover:shadow-xl hover:shadow-emerald-950/20">
          <div class="absolute -right-10 -top-10 h-32 w-32 rounded-full bg-emerald-500/10 blur-3xl"></div>

          <div class="relative flex items-center justify-between">
            <span class="text-xs font-bold tracking-widest text-slate-400">ABGESCHLOSSEN</span>
            <span class="flex h-10 w-10 items-center justify-center rounded-xl bg-emerald-500/15 text-xl text-emerald-300">✓</span>
          </div>

          <strong class="relative mt-6 block text-4xl font-extrabold text-white">
            {{ stats.done }}
          </strong>

          <p class="relative mt-2 text-sm text-slate-400">Erfolgreich erledigt</p>

          <div class="relative mt-5 h-1.5 overflow-hidden rounded-full bg-white/5">
            <div class="h-full rounded-full bg-emerald-400 transition-all duration-700" :style="{ width: percentage(stats.done) + '%' }"></div>
          </div>
        </div>

      </div>
    </section>


    <!-- BOARDS -->
    <section class="rounded-2xl border border-white/10 bg-slate-900/70 p-6 shadow-xl shadow-black/10 animate-fade-up" style="animation-delay: 300ms">

      <div class="mb-6 flex items-center justify-between gap-4">
        <div>
          <h2 class="text-xl font-bold text-white">Meine Boards</h2>
          <p class="mt-1 text-sm text-slate-400">
            Boards, bei denen du angemeldet bist
          </p>
        </div>

        <router-link
          to="/boards"
          class="inline-flex items-center gap-2 rounded-xl border border-white/10 bg-white/5 px-4 py-2.5 text-sm font-semibold text-gray-300 transition-all duration-300 hover:border-violet-500/40 hover:bg-violet-500/10 hover:text-white"
        >
          Alle anzeigen
          <span>↗</span>
        </router-link>
      </div>


      <!-- LOADING -->
      <div v-if="loading" class="flex min-h-52 flex-col items-center justify-center gap-4 text-slate-400">
        <div class="h-9 w-9 animate-spin rounded-full border-2 border-violet-500/20 border-t-violet-400"></div>
        <p class="text-sm">Boards werden geladen ...</p>
      </div>


      <!-- EMPTY -->
      <div v-else-if="boards.length === 0" class="flex min-h-64 flex-col items-center justify-center text-center">
        <div class="mb-5 flex h-16 w-16 items-center justify-center rounded-2xl bg-violet-500/10 text-3xl text-violet-300">
          ▦
        </div>

        <h3 class="text-lg font-bold text-white">Noch keine Boards vorhanden</h3>

        <p class="mt-2 max-w-sm text-sm leading-6 text-slate-400">
          Erstelle dein erstes Board und organisiere deine Projekte.
        </p>

        <router-link
          to="/boards"
          class="mt-6 rounded-xl bg-gradient-to-r from-violet-600 to-indigo-600 px-5 py-3 font-semibold text-white transition-all duration-300 hover:-translate-y-1 hover:shadow-lg hover:shadow-violet-500/20"
        >
          Zu meinen Boards →
        </router-link>
      </div>


      <!-- BOARD LIST -->
      <div v-else class="grid grid-cols-1 gap-3 md:grid-cols-2">

        <router-link
          v-for="(board, index) in boards"
          :key="board.id"
          :to="`/boards/${board.id}`"
          class="group flex min-w-0 items-center gap-4 rounded-xl border border-white/5 bg-slate-950/50 p-4 transition-all duration-300 hover:translate-x-1 hover:border-violet-500/40 hover:bg-violet-500/5"
          :style="{ animationDelay: `${index * 80}ms` }"
        >

          <div class="flex h-12 w-12 shrink-0 items-center justify-center rounded-xl bg-violet-500/15 text-xl text-violet-300 transition-transform duration-300 group-hover:scale-110">
            ▦
          </div>

          <div class="min-w-0 flex-1">
            <h3 class="truncate font-semibold text-white">
              {{ board.title }}
            </h3>

            <p class="mt-1 text-xs text-slate-500">
              Projektboard
            </p>
          </div>

          <span class="text-lg text-slate-500 transition-all duration-300 group-hover:translate-x-1 group-hover:text-violet-300">
            →
          </span>

        </router-link>

      </div>

    </section>

  </div>
</template>


<script setup>
import { ref, computed, onMounted } from 'vue'

import {
  loadBoards,
  loadBoard,
  loadProfile
} from '../services/boardService'

const firstName = ref('')
const lastName = ref('')
const email = ref('')

const boards = ref([])
const loading = ref(true)

const stats = ref({
  total: 0,
  todo: 0,
  inProgress: 0,
  done: 0
})

const displayName = computed(() => {
  const name = `${firstName.value || ''} ${lastName.value || ''}`.trim()

  return name || email.value || 'Nutzer'
})

function percentage(value) {
  if (!stats.value.total) return 0

  return Math.round((value / stats.value.total) * 100)
}

async function refreshBoards() {
  boards.value = await loadBoards()
  await loadTaskStats()
}

async function loadTaskStats() {
  const loadedBoards = await Promise.all(
    boards.value.map(board => loadBoard(board.id))
  )

  const allTasks = loadedBoards.flatMap(board =>
    (board.taskLists || []).flatMap(list =>
      (list.tasks || []).map(task => ({
        ...task,
        listTitle: list.title?.toLowerCase().trim()
      }))
    )
  )

  stats.value.total = allTasks.length

  stats.value.todo = allTasks.filter(task =>
    task.listTitle === 'todo'
  ).length

  stats.value.inProgress = allTasks.filter(task =>
    task.listTitle === 'in progress'
  ).length

  stats.value.done = allTasks.filter(task =>
    task.listTitle === 'done'
  ).length
}

async function load() {
  const profile = await loadProfile()

  firstName.value = profile.firstName || ''
  lastName.value = profile.lastName || ''
  email.value = profile.email || ''
}

onMounted(async () => {
  try {
    await Promise.all([
      refreshBoards(),
      load()
    ])
  } catch (error) {
    console.error('Fehler beim Laden des Dashboards:', error)
  } finally {
    loading.value = false
  }
})
</script>
