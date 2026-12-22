
<template>
  <nav class="relative z-50 border-b border-white/[0.08] bg-slate-950/90 px-4 py-3 backdrop-blur-xl sm:px-6 lg:px-8">

    <div class="mx-auto flex max-w-[1600px] items-center justify-between gap-4">

      <!-- Logo -->
      <router-link to="/dashboard" class="flex shrink-0 items-center gap-3">
        <img
          src="../assets/img/Logo.png"
          alt="Task Manager Logo"
          class="h-12 w-auto object-contain transition duration-200 hover:scale-105"
        />
      </router-link>

      <template v-if="!isAuthPage()">

        <!-- Navigation -->
        <div class="hidden items-center gap-2 sm:flex">
          <router-link
            to="/dashboard"
            class="rounded-xl px-4 py-2.5 text-sm font-medium text-slate-400 transition duration-200 hover:bg-white/[0.05] hover:text-white"
            active-class="!bg-violet-500/10 !text-violet-300"
          >
            <span class="mr-2">⌂</span>
            Dashboard
          </router-link>

          <router-link
            to="/boards"
            class="rounded-xl px-4 py-2.5 text-sm font-medium text-slate-400 transition duration-200 hover:bg-white/[0.05] hover:text-white"
            active-class="!bg-violet-500/10 !text-violet-300"
          >
            <span class="mr-2">▦</span>
            Boards
          </router-link>
        </div>

        <!-- User actions -->
        <div class="flex items-center gap-2 sm:gap-3">

          <button
            @click="showProfileModal = true"
            class="rounded-xl border border-white/10 bg-white/[0.04] px-3 py-2.5 text-xs font-semibold text-slate-300 transition hover:border-violet-500/30 hover:bg-violet-500/10 hover:text-violet-300 sm:px-4 sm:text-sm"
          >
            <span class="mr-1 sm:mr-2">⚙</span>
            <span class="hidden sm:inline">Profil bearbeiten</span>
            <span class="sm:hidden">Profil</span>
          </button>

          <button
            @click="handleLogout"
            class="rounded-xl bg-red-500/10 px-3 py-2.5 text-xs font-semibold text-red-400 transition hover:bg-red-500/20 hover:text-red-300 sm:px-4 sm:text-sm"
          >
            <span class="mr-1 sm:mr-2">↪</span>
            Abmelden
          </button>

        </div>
      </template>
    </div>

    <!-- Mobile navigation -->
    <template v-if="!isAuthPage()">
      <div class="mt-3 flex gap-2 border-t border-white/[0.06] pt-3 sm:hidden">
        <router-link
          to="/dashboard"
          class="flex-1 rounded-lg px-3 py-2 text-center text-sm font-medium text-slate-400 transition hover:bg-white/[0.05] hover:text-white"
          active-class="!bg-violet-500/10 !text-violet-300"
        >
          Dashboard
        </router-link>

        <router-link
          to="/boards"
          class="flex-1 rounded-lg px-3 py-2 text-center text-sm font-medium text-slate-400 transition hover:bg-white/[0.05] hover:text-white"
          active-class="!bg-violet-500/10 !text-violet-300"
        >
          Boards
        </router-link>
      </div>
    </template>

    <!-- Profile Modal -->
    <Teleport to="body">
      <div
        v-if="showProfileModal"
        class="fixed inset-0 z-[100] flex items-center justify-center bg-black/70 p-4 backdrop-blur-sm"
        @click.self="showProfileModal = false"
      >
        <div class="relative w-full max-w-md rounded-2xl border border-white/10 bg-slate-900 p-6 shadow-2xl shadow-black/40 sm:p-8">

          <button
            @click="showProfileModal = false"
            class="absolute right-4 top-4 flex h-8 w-8 items-center justify-center rounded-full border border-white/10 text-slate-400 transition hover:border-red-500/30 hover:bg-red-500/10 hover:text-red-400"
            aria-label="Schließen"
          >
            ✕
          </button>

          <div class="mb-6">
            <h2 class="text-xl font-bold text-white">
              Profil bearbeiten
            </h2>
            <p class="mt-1 text-sm text-slate-400">
              Verwalte deine persönlichen Daten.
            </p>
          </div>

          <ProfileView @saved="showProfileModal = false" />

        </div>
      </div>
    </Teleport>

  </nav>
</template>

<script setup>
import { useRouter, useRoute } from 'vue-router'
import { logout } from '../services/auth'
import { ref } from 'vue'
import ProfileView from '@/views/ProfileView.vue'

const router = useRouter()
const route = useRoute()
const showProfileModal = ref(false)

const handleLogout = () => {
  logout()
  router.push({ name: 'login' })
}

const isAuthPage = () =>
  ['login', 'register'].includes(route.name)
</script>
