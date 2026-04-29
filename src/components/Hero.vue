<template>
  <section class="min-h-screen flex items-center justify-center text-center px-6">

    <div v-motion
      :initial="{ opacity: 0, y: 50 }"
      :enter="{ opacity: 1, y: 0, transition: { duration: 800 } }"
      class="max-w-3xl"
    >

      <h1 class="text-5xl md:text-7xl font-bold mb-6">
        Hola, soy <span class="text-purple-500">Jeferson</span>
      </h1>

      <p class="text-lg md:text-2xl text-gray-400 mb-6">
        Desarrollo soluciones seguras, escalables y reales
      </p>

      <p class="text-gray-500 mb-8">
        Creador de <span class="text-purple-400">GuardianDevice</span>
      </p>

      <button class="bg-purple-600 px-6 py-3 rounded-xl hover:bg-purple-700 transition">
        Ver proyectos
      </button>

    </div>

  </section>
</template>