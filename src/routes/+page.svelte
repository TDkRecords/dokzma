<script>
    import ImagesDokzma from "$lib/components/ImagesDokzma.svelte";
    import Biograph from "$lib/components/Biograph.svelte";
    import SocialMedia from "$lib/components/SocialMedia.svelte";
</script>

<main class="min-h-screen bg-[#060606] text-white">
    <section
        class="relative overflow-hidden bg-[radial-gradient(ellipse_at_top,rgba(255,0,0,0.18),transparent_40%)] px-6 py-16 sm:px-8 lg:px-10"
    >
        <div
            class="mx-auto flex max-w-7xl flex-col gap-12 lg:grid lg:grid-cols-[1.2fr_0.8fr] lg:items-start lg:gap-16"
        >
            <div class="space-y-8">
                <div class="space-y-5">
                    <p
                        class="text-sm uppercase tracking-[0.36em] text-red-500 sm:text-base"
                    >
                        Dokzma
                    </p>
                </div>

                <div class="flex flex-col gap-4 sm:flex-row sm:items-center">
                    <a
                        href="#spotify"
                        class="inline-flex items-center justify-center rounded-full bg-red-500 px-7 py-3 text-sm font-semibold uppercase tracking-[0.14em] text-white transition hover:bg-red-400"
                        >Escuchar ahora</a
                    >
                    <a
                        href="#social"
                        class="inline-flex items-center justify-center rounded-full border border-white/10 bg-white/5 px-7 py-3 text-sm font-semibold uppercase tracking-[0.14em] text-white transition hover:border-red-500/60 hover:text-red-300"
                        >Seguir en redes</a
                    >
                </div>

                <ImagesDokzma />

                <div class="grid gap-4 sm:grid-cols-2">
                    <div
                        class="rounded-4xl border border-white/10 bg-white/5 p-6 text-white shadow-[0_30px_80px_rgba(0,0,0,0.35)]"
                    >
                        <p
                            class="text-sm uppercase tracking-[0.28em] text-red-500"
                        >
                            Estilo
                        </p>
                        <p class="mt-4 text-xl font-semibold">Trap y calle</p>
                        <p class="mt-3 text-sm leading-7 text-slate-300">
                            Ritmos urbanos, producción moderna y una voz que se
                            impone en cada track.
                        </p>
                    </div>
                    <div
                        class="rounded-4xl border border-white/10 bg-white/5 p-6 text-white shadow-[0_30px_80px_rgba(0,0,0,0.35)]"
                    >
                        <p
                            class="text-sm uppercase tracking-[0.28em] text-red-500"
                        >
                            Vibe
                        </p>
                        <p class="mt-4 text-xl font-semibold">
                            Oscuro y potente
                        </p>
                        <p class="mt-3 text-sm leading-7 text-slate-300">
                            Un universo visual agresivo con energía intensa y
                            mensaje directo.
                        </p>
                    </div>
                </div>
            </div>

            <div class="space-y-8">
                <Biograph />
                <div
                    class="rounded-4xl border border-white/10 bg-white/5 p-6 text-slate-200 shadow-[0_30px_80px_rgba(0,0,0,0.35)] backdrop-blur-sm"
                >
                    <p class="text-sm uppercase tracking-[0.28em] text-red-500">
                        Proyección
                    </p>
                    <h2 class="mt-4 text-3xl font-semibold text-white">
                        Conectando con la nueva generación
                    </h2>
                    <p class="mt-4 text-sm leading-7 text-slate-300">
                        Dokzma no solo suena; hace que cada verso se sienta como
                        una declaración. Sus lanzamientos buscan que todos sepan
                        que la calle está viva.
                    </p>
                </div>
            </div>
        </div>
    </section>

    <section id="bio" class="px-6 py-14 sm:px-8 lg:px-10">
        <div
            class="mx-auto grid max-w-7xl gap-10 lg:grid-cols-[0.95fr_0.85fr] lg:items-start lg:gap-12"
        >
            <div class="space-y-6">
                <p class="text-sm uppercase tracking-[0.28em] text-red-500">
                    Perfil de artista
                </p>
                <h2 class="text-4xl font-semibold text-white sm:text-5xl">
                    La esencia de Dokzma.
                </h2>
                <p class="max-w-2xl text-base leading-8 text-slate-300">
                    Desde los barrios hasta los escenarios, Dokzma trae un
                    sonido que explota en cada track. Su presencia visual, su
                    actitud y sus letras crean un movimiento propio.
                </p>
            </div>
            <div id="social">
                <SocialMedia />
            </div>
        </div>
    </section>

    <section class="px-6 pb-20 sm:px-8 lg:px-10">
        <div class="mx-auto max-w-7xl space-y-10">
            <div class="grid gap-8 lg:grid-cols-3">
                <article
                    class="rounded-4xl border border-white/10 bg-white/5 p-7 text-white shadow-[0_30px_80px_rgba(0,0,0,0.35)]"
                >
                    <span
                        class="inline-flex rounded-full bg-red-500/15 px-3 py-1 text-xs uppercase tracking-[0.35em] text-red-300"
                        >Acústico</span
                    >
                    <h3 class="mt-6 text-2xl font-semibold">Beat cortante</h3>
                    <p class="mt-3 text-sm leading-7 text-slate-300">
                        Sonidos crudos, bajos profundos y una producción que
                        golpea fuerte.
                    </p>
                </article>
                <article
                    class="rounded-4xl border border-white/10 bg-white/5 p-7 text-white shadow-[0_30px_80px_rgba(0,0,0,0.35)]"
                >
                    <span
                        class="inline-flex rounded-full bg-red-500/15 px-3 py-1 text-xs uppercase tracking-[0.35em] text-red-300"
                        >Lyric</span
                    >
                    <h3 class="mt-6 text-2xl font-semibold">Fuera el filtro</h3>
                    <p class="mt-3 text-sm leading-7 text-slate-300">
                        Letras directas que no ocultan nada, cargadas de emoción
                        y realidad.
                    </p>
                </article>
                <article
                    class="rounded-4xl border border-white/10 bg-white/5 p-7 text-white shadow-[0_30px_80px_rgba(0,0,0,0.35)]"
                >
                    <span
                        class="inline-flex rounded-full bg-red-500/15 px-3 py-1 text-xs uppercase tracking-[0.35em] text-red-300"
                        >Visual</span
                    >
                    <h3 class="mt-6 text-2xl font-semibold">Impacto total</h3>
                    <p class="mt-3 text-sm leading-7 text-slate-300">
                        Imágenes fuertes, estética urbana y un mundo que no pasa
                        desapercibido.
                    </p>
                </article>
            </div>

            <div
                class="rounded-4xl border border-white/10 bg-white/5 p-8 text-white shadow-[0_30px_80px_rgba(0,0,0,0.35)] sm:p-10"
            >
                <div
                    class="flex flex-col gap-6 lg:flex-row lg:items-center lg:justify-between my-5"
                >
                    <div>
                        <p
                            class="text-sm uppercase tracking-[0.28em] text-red-500"
                        >
                            Ultimo Lanzamiento
                        </p>
                        <h2 class="mt-4 text-3xl font-semibold text-white">
                            Album: DUAL
                        </h2>
                    </div>
                    <a
                        href="#social"
                        class="inline-flex items-center justify-center rounded-full bg-red-500 px-6 py-3 text-sm font-semibold uppercase tracking-[0.14em] text-white transition hover:bg-red-400"
                    >
                        Ver redes
                    </a>
                </div>
                <iframe
                    id="spotify"
                    title="Spotify Embed"
                    data-testid="embed-iframe"
                    style="border-radius:12px"
                    src="https://open.spotify.com/embed/album/0x7SWLHo4TnDtWa3BzT8Kk?utm_source=generator"
                    width="100%"
                    height="152"
                    frameBorder="0"
                    allowfullscreen=""
                    allow="autoplay; clipboard-write; encrypted-media; fullscreen; picture-in-picture"
                    loading="lazy"
                ></iframe>
            </div>
        </div>
    </section>

    <section
        class="border-t border-white/10 px-6 py-8 text-slate-400 sm:px-8 lg:px-10"
    >
        <div
            class="mx-auto flex max-w-7xl flex-col gap-4 sm:flex-row sm:items-center sm:justify-between"
        >
            <p class="text-sm">© 2026 Dokzma.</p>
        </div>
    </section>
</main>
