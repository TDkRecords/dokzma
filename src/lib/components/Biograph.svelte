<script>
  let { title = "La historia de Dokzma" } = $props();
</script>

<section
  class="rounded-4xl border border-white/10 bg-white/5 p-8 text-white shadow-[0_30px_80px_rgba(0,0,0,0.4)] backdrop-blur-sm sm:p-10"
>
  <p class="mb-4 text-sm uppercase tracking-[0.28em] text-red-500">Biografía</p>
  <h2 class="mb-6 text-4xl font-semibold leading-tight sm:text-5xl">{title}</h2>
  <p class="mb-6 max-w-2xl text-base leading-8 text-slate-200 sm:text-lg">
    Dokzma es un artista urbano que transforma el dolor, la energía y el fuego
    de la calle en música. Sus letras intensas, su voz cruda y sus ritmos
    oscuros conectan con quienes sienten que no encajan.
  </p>
  <ul class="space-y-4 text-slate-300">
    <li class="flex items-start gap-3">
      <span class="mt-1 inline-flex h-3 w-3 rounded-full bg-red-500"></span>
      Ritmos urbanos y producción moderna.
    </li>
    <li class="flex items-start gap-3">
      <span class="mt-1 inline-flex h-3 w-3 rounded-full bg-red-500"></span>
      Letras directas y cargadas de sentimiento.
    </li>
    <li class="flex items-start gap-3">
      <span class="mt-1 inline-flex h-3 w-3 rounded-full bg-red-500"></span>
      Presencia visual poderosa en cada lanzamiento.
    </li>
  </ul>
</section>
