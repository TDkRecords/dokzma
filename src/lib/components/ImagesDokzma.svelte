<script>
  let { image = "/images/dokzma profile image.jpg" } = $props();
</script>

<div
  class="relative overflow-hidden rounded-4xl border border-red-600/60 bg-black/40 shadow-[0_30px_80px_rgba(0,0,0,0.45)]"
>
  <img
    class="aspect-square w-full object-cover transition duration-500 ease-out hover:scale-[1.02]"
    src={image}
    alt="Dokzma"
  />
  <div
    class="absolute left-5 bottom-5 rounded-full border border-red-500/90 bg-black/75 px-5 py-3 text-sm uppercase tracking-[0.22em] text-white shadow-lg shadow-black/40"
  >
    Dokzma
  </div>
</div>
