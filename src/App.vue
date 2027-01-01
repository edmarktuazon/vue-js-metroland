<script setup>
import { Button } from '@/components/ui/button'
import { Toaster, toast } from 'vue-sonner'
import 'vue-sonner/style.css'
</script>

<template>
  <div class="min-h-screen bg-slate-100">
    <header class="bg-emerald-800 p-6 text-white">
      <h1 class="text-2xl font-bold">Metroland Terraces</h1>
    </header>

    <main class="p-4">
      <Toaster />
      <Button class="bg-red-500" @click="() => toast('Toast has been created')">Test button</Button>
      <RouterView />
    </main>
  </div>
</template>
