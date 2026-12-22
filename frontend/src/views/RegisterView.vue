
<template>
  <div class="flex min-h-[75vh] items-center justify-center px-4 py-12">

    <div class="w-full max-w-md">

      <!-- Logo / Intro -->
      <div class="mb-8 text-center">
        <div class="mx-auto mb-5 flex h-16 w-16 items-center justify-center rounded-2xl bg-gradient-to-br from-violet-500 to-indigo-600 text-3xl font-bold text-white shadow-lg shadow-violet-500/20">
          T
        </div>

        <h1 class="text-3xl font-bold tracking-tight text-white">
          Erstelle deinen Account
        </h1>

        <p class="mt-2 text-sm text-slate-400">
          Starte jetzt und organisiere deine Projekte.
        </p>
      </div>

      <!-- Register Card -->
      <div class="rounded-2xl border border-white/10 bg-slate-900/80 p-6 shadow-2xl shadow-black/20 backdrop-blur-xl sm:p-8">

        <div class="mb-7">
          <h2 class="text-xl font-semibold text-white">
            Registrieren
          </h2>
          <p class="mt-1 text-sm text-slate-400">
            Erstelle deinen persönlichen Zugang.
          </p>
        </div>

        <form @submit.prevent="handleRegister" class="space-y-5">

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
              minlength="6"
              placeholder="Mindestens 6 Zeichen"
              class="w-full rounded-xl border border-white/10 bg-slate-950/70 px-4 py-3 text-sm text-white outline-none transition placeholder:text-slate-600 focus:border-violet-500 focus:ring-2 focus:ring-violet-500/20"
            />

            <span class="mt-2 block text-xs text-slate-500">
              Mindestens 6 Zeichen.
            </span>
          </label>

          <!-- Repeat Password -->
          <label class="block">
            <span class="mb-2 block text-sm font-medium text-slate-300">
              Passwort wiederholen
            </span>

            <input
              v-model="repeatPassword"
              type="password"
              required
              minlength="6"
              placeholder="Passwort erneut eingeben"
              class="w-full rounded-xl border border-white/10 bg-slate-950/70 px-4 py-3 text-sm text-white outline-none transition placeholder:text-slate-600 focus:border-violet-500 focus:ring-2 focus:ring-violet-500/20"
            />
          </label>

          <!-- Success -->
          <div
            v-if="success"
            class="rounded-xl border border-emerald-500/20 bg-emerald-500/10 px-4 py-3 text-sm text-emerald-400"
          >
            <span class="mr-2">✓</span>
            {{ success }}
          </div>

          <!-- Error -->
          <div
            v-if="error"
            class="rounded-xl border border-red-500/20 bg-red-500/10 px-4 py-3 text-sm text-red-300"
          >
            <span class="mr-2">!</span>
            {{ error }}
          </div>

          <!-- Submit -->
          <button
            type="submit"
            class="w-full rounded-xl bg-gradient-to-r from-violet-600 to-indigo-600 px-4 py-3 font-semibold text-white shadow-lg shadow-violet-500/20 transition duration-200 hover:-translate-y-0.5 hover:from-violet-500 hover:to-indigo-500 hover:shadow-violet-500/30 active:translate-y-0"
          >
            Account erstellen
            <span class="ml-2">→</span>
          </button>

        </form>

        <!-- Login Link -->
        <div class="mt-7 border-t border-white/[0.08] pt-6 text-center">
          <p class="text-sm text-slate-400">
            Schon einen Account?
            <router-link
              to="/login"
              class="ml-1 font-semibold text-violet-400 transition hover:text-violet-300"
            >
              Jetzt anmelden
            </router-link>
          </p>
        </div>

      </div>

      <p class="mt-6 text-center text-xs text-slate-600">
        Dein Projektmanagement. Einfach und übersichtlich.
      </p>

    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import { useRouter } from 'vue-router'
import { register } from '../services/auth'

const router = useRouter()
const email = ref('')
const password = ref('')
const repeatPassword = ref('')
const error = ref('')
const success = ref('')

const handleRegister = async () => {
  error.value = ''
  success.value = ''

  if (password.value !== repeatPassword.value) {
    error.value = 'Passwörter stimmen nicht überein.'
    return
  }

  try {
    await register(email.value, password.value, repeatPassword.value)
    success.value = 'Registrierung erfolgreich. Bitte melde dich an.'
    setTimeout(() => router.push({ name: 'login' }), 1200)
  } catch (err) {
    error.value = err.response?.data?.error || 'Registrierung fehlgeschlagen'
  }
}
</script>
