<script setup>
const irAProyectos = () => {
  const section = document.getElementById('proyectos')
  section?.scrollIntoView({ behavior: 'smooth' })
}
const irAHabilidades = () => {
  const section = document.getElementById('habilidades')
  section?.scrollIntoView({ behavior: 'smooth' })
}
</script>

<template>
  <div class="bg-black text-white">

    <!-- 🔥 HERO -->
    <div class="min-h-screen flex items-center justify-center px-6">
      
      <div 
        v-motion
        :initial="{ opacity: 0, y: 40 }"
        :enter="{ opacity: 1, y: 0, transition: { duration: 800 } }"
        class="text-center max-w-3xl"
      >
        
        <h1 class="text-5xl md:text-7xl font-bold leading-tight mb-6">
          Hola, soy <span class="text-purple-500">Jeferson</span>
        </h1>

        <p class="text-lg md:text-2xl text-gray-400 mb-8">
          Desarrollador Full Stack enfocado en 
          <span class="text-white font-semibold">
            seguridad, backend y soluciones reales
          </span>
        </p>

        <p class="text-gray-500 mb-10">
          Actualmente construyendo 
          <span class="text-purple-400 font-medium">
            GuardianDevice
          </span>, una solución para rastrear dispositivos robados y proteger la información.
        </p>

        <div class="flex justify-center gap-4 flex-wrap">
          <button 
            @click="irAProyectos"
            class="bg-purple-600 hover:bg-purple-700 px-6 py-3 rounded-xl font-semibold transition"
          >
            Ver proyectos
          </button>

<button 
  @click="irAHabilidades"
  class="border border-gray-600 hover:border-white px-6 py-3 rounded-xl transition"
>
  Habilidades
</button>
        </div>

      </div>

    </div>

    <!-- 🔥 PROYECTOS -->
    <section id="proyectos" class="min-h-screen px-6 py-20">

      <h2 class="text-4xl font-bold text-center mb-12">
        Proyectos
      </h2>

      <div class="max-w-5xl mx-auto">

        <div 
          v-motion
          :initial="{ opacity: 0, y: 60 }"
          :visible="{ opacity: 1, y: 0, transition: { duration: 600 } }"
          class="bg-gray-900 border border-gray-800 rounded-2xl p-8 
                 hover:scale-105 hover:shadow-[0_0_30px_rgba(168,85,247,0.3)] 
                 transition duration-300"
        >

          <h3 class="text-2xl font-bold text-purple-400 mb-4 tracking-wide">
            GuardianDevice
          </h3>

          <p class="text-gray-400 mb-6">
            Plataforma para rastrear dispositivos robados en tiempo real, incluso si el dispositivo está bloqueado o apagado, 
            asegurando la protección total de la información.
          </p>

          <div class="flex gap-2 flex-wrap text-sm">
            <span class="bg-gray-800 px-3 py-1 rounded hover:bg-purple-600 transition cursor-default">
              Node.js
            </span>
            <span class="bg-gray-800 px-3 py-1 rounded hover:bg-purple-600 transition cursor-default">
              React
            </span>
            <span class="bg-gray-800 px-3 py-1 rounded hover:bg-purple-600 transition cursor-default">
              PostgreSQL
            </span>
          </div>

        </div>

      </div>

    </section>

    <section id="sobre-mi" class="min-h-screen px-6 py-20">

  <div class="max-w-4xl mx-auto text-center">

    <h2 class="text-4xl font-bold mb-10">
      Sobre mí
    </h2>

    <div 
      v-motion
      :initial="{ opacity: 0, y: 60 }"
      :visible="{ opacity: 1, y: 0, transition: { duration: 600 } }"
      class="text-gray-400 leading-relaxed space-y-6"
    >

      <p>
        Soy desarrollador Full Stack enfocado en la creación de soluciones reales, seguras y escalables.
        Me especializo en backend, lógica de negocio y arquitectura de sistemas.
      </p>

      <p>
        Actualmente estoy desarrollando <span class="text-purple-400 font-medium">GuardianDevice</span>, 
        una plataforma diseñada para rastrear dispositivos robados y proteger la información incluso en escenarios críticos.
      </p>

      <p>
        Me interesa construir software que no solo funcione, sino que resuelva problemas reales, 
        con enfoque en seguridad, rendimiento y experiencia del usuario.
      </p>

    </div>

  </div>

</section>
<section id="habilidades" class="min-h-screen px-6 py-20">

  <div class="max-w-5xl mx-auto text-center">

    <h2 class="text-4xl font-bold mb-12">
      Habilidades
    </h2>

    <div 
      v-motion
      :initial="{ opacity: 0, y: 60 }"
      :visible="{ opacity: 1, y: 0, transition: { duration: 600 } }"
      class="grid md:grid-cols-2 gap-10"
    >

      <!-- 🔥 FRONTEND -->
      <div class="bg-gray-900 border border-gray-800 rounded-2xl p-6">

        <h3 class="text-xl font-semibold mb-6 text-purple-400">
          Frontend
        </h3>

        <div class="space-y-4 text-left">

          <div>
            <p class="mb-1">JavaScript</p>
            <div class="w-full bg-gray-800 h-2 rounded">
              <div class="bg-purple-500 h-2 rounded w-[85%]"></div>
            </div>
          </div>

          <div>
            <p class="mb-1">React</p>
            <div class="w-full bg-gray-800 h-2 rounded">
              <div class="bg-purple-500 h-2 rounded w-[80%]"></div>
            </div>
          </div>

          <div>
            <p class="mb-1">HTML / CSS</p>
            <div class="w-full bg-gray-800 h-2 rounded">
              <div class="bg-purple-500 h-2 rounded w-[90%]"></div>
            </div>
          </div>

        </div>

      </div>

      <!-- 🔥 BACKEND -->
      <div class="bg-gray-900 border border-gray-800 rounded-2xl p-6">

        <h3 class="text-xl font-semibold mb-6 text-purple-400">
          Backend
        </h3>

        <div class="space-y-4 text-left">

          <div>
            <p class="mb-1">Node.js</p>
            <div class="w-full bg-gray-800 h-2 rounded">
              <div class="bg-purple-500 h-2 rounded w-[85%]"></div>
            </div>
          </div>

          <div>
            <p class="mb-1">PostgreSQL</p>
            <div class="w-full bg-gray-800 h-2 rounded">
              <div class="bg-purple-500 h-2 rounded w-[75%]"></div>
            </div>
          </div>

          <div>
            <p class="mb-1">APIs REST</p>
            <div class="w-full bg-gray-800 h-2 rounded">
              <div class="bg-purple-500 h-2 rounded w-[80%]"></div>
            </div>
          </div>

        </div>

      </div>

    </div>

  </div>

</section>

  </div>
</template>