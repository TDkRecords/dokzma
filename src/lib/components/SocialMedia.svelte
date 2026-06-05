<script>
    let links = [
        {
            name: "Youtube",
            url: "https://www.youtube.com/@dokzma",
            icon: "fab fa-youtube",
        },
        {
            name: "Spotify",
            url: "https://open.spotify.com/intl-es/artist/08RdnVmCLQRsbl2mUkIwOo",
            icon: "fab fa-spotify",
        },
        {
            name: "Instagram",
            url: "https://www.instagram.com/dokzma_",
            icon: "fab fa-instagram",
        },
        {
            name: "TikTok",
            url: "https://www.tiktok.com/@dokzma_",
            icon: "fab fa-tiktok",
        },
    ];
</script>

<section
    class="rounded-4xl border border-white/10 bg-white/5 p-6 text-white shadow-[0_30px_80px_rgba(0,0,0,0.4)] sm:p-8"
>
    <p class="mb-5 text-sm uppercase tracking-[0.28em] text-red-500">Síguelo</p>
    <div class="space-y-4">
        {#each links as link}
            <a
                href={link.url}
                target="_blank"
                rel="noreferrer"
                class="flex items-center gap-4 rounded-3xl border border-white/10 bg-white/5 px-5 py-4 text-sm text-slate-100 transition hover:-translate-y-1 hover:bg-red-500/10 hover:text-white"
            >
                <i
                    class={link.icon + " text-lg text-red-500"}
                    aria-hidden="true"
                ></i>
                <span>{link.name}</span>
            </a>
        {/each}
    </div>
</section>
