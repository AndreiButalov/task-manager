
<template>
  <div class="flex min-h-[75vh] items-center justify-center px-4 py-12">

    <div class="w-full max-w-md">

      <!-- Logo / Intro -->
      <div class="mb-8 text-center">
        <div class="mx-auto mb-5 flex h-16 w-16 items-center justify-center rounded-2xl bg-gradient-to-br from-violet-500 to-indigo-600 text-3xl font-bold text-white shadow-lg shadow-violet-500/20">
          T
        </div>

        <h1 class="text-3xl font-bold tracking-tight text-white">
          Willkommen zurück!
        </h1>

        <p class="mt-2 text-sm text-slate-400">
          Melde dich an und arbeite an deinen Projekten weiter.
        </p>
      </div>

      <!-- Login Card -->
      <div class="rounded-2xl border border-white/10 bg-slate-900/80 p-6 shadow-2xl shadow-black/20 backdrop-blur-xl sm:p-8">

        <div class="mb-7">
          <h2 class="text-xl font-semibold text-white">Anmelden</h2>
          <p class="mt-1 text-sm text-slate-400">
            Gib deine Zugangsdaten ein.
          </p>
        </div>

        <form @submit.prevent="handleLogin" class="space-y-5">

          <!-- Email -->
          <label class="block">
            <span class="mb-2 block text-sm font-medium text-slate-300">
              E-Mail-Adresse
            </span>

            <input
              v-model="email"
              type="email"
              required
              placeholder="name@example.com"
              class="w-full rounded-xl border border-white/10 bg-slate-950/70 px-4 py-3 text-sm text-white outline-none transition placeholder:text-slate-600 focus:border-violet-500 focus:ring-2 focus:ring-violet-500/20"
            />
          </label>

          <!-- Password -->
          <label class="block">
            <span class="mb-2 block text-sm font-medium text-slate-300">
              Passwort
            </span>

            <input
              v-model="password"
              type="password"
              required
              placeholder="Dein Passwort"
              class="w-full rounded-xl border border-white/10 bg-slate-950/70 px-4 py-3 text-sm text-white outline-none transition placeholder:text-slate-600 focus:border-violet-500 focus:ring-2 focus:ring-violet-500/20"
            />
          </label>

          <!-- Error -->
          <div
            v-if="error"
            class="rounded-xl border border-red-500/20 bg-red-500/10 px-4 py-3 text-sm text-red-300"
          >
            {{ error }}
          </div>

          <!-- Submit -->
          <button
            type="submit"
            class="w-full rounded-xl bg-gradient-to-r from-violet-600 to-indigo-600 px-4 py-3 font-semibold text-white shadow-lg shadow-violet-500/20 transition duration-200 hover:-translate-y-0.5 hover:from-violet-500 hover:to-indigo-500 hover:shadow-violet-500/30 active:translate-y-0"
          >
            Einloggen
            <span class="ml-2">→</span>
          </button>

        </form>

        <!-- Register Link -->
        <div class="mt-7 border-t border-white/[0.08] pt-6 text-center">
          <p class="text-sm text-slate-400">
            Noch keinen Account?
            <router-link
              to="/register"
              class="ml-1 font-semibold text-violet-400 transition hover:text-violet-300"
            >
              Jetzt registrieren
            </router-link>
          </p>
        </div>

      </div>

      <p class="mt-6 text-center text-xs text-slate-600">
        Organisiere deine Aufgaben. Behalte den Überblick.
      </p>

    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import { useRouter } from 'vue-router'
import { login } from '../services/auth'

const router = useRouter()
const email = ref('')
const password = ref('')
const error = ref('')

const handleLogin = async () => {
  error.value = ''

  try {
    await login(email.value, password.value)
    router.push({ name: 'dashboard' })
  } catch (err) {
    error.value = err.response?.data?.error || 'Login fehlgeschlagen'
  }
}
</script>
