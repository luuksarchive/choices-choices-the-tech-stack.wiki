# 🏗️ Build

The website will be built in Astro. The content will be fetched on the server from DatoCMS. The complex data will be fetched from Supabase.

## Astro

During the build process I stumbled on a problem. Astro by default doesn't really support framework like JavaScript like you can do with Sveltekit, React & Vue. So I need to rethink my way of how I wanted to structure this project. Astro explains in their docs that if you want to use client-side JavaScript you can include components from Svelte, React or Vue. I have installed the astro/svelte package. This gives Astro the ability to render and user Svelte components. This makes my life pretty easy. I can just copy current components from the Sveltekit project and paste it in Astro and include it in the template.

https://github.com/luukbrauckmann/sprint-15-l1/blob/688e974ed4940b4fa9564a6d62e13eec2d81ebbf/src/components/Dashboard.svelte?plain=1#L1-L438