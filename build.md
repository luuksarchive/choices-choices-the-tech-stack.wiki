# 🏗️ Build

The website will be built in Astro. The content will be fetched on the server from DatoCMS. The complex data will be fetched from Supabase.

## <img src="https://github.com/luukbrauckmann/sprint-15-l1/assets/47314813/c71483a3-babf-4461-a4ff-9e02738e2600" alt="Astro" width="16" height="16"> Astro

During the build process I stumbled on a problem. Astro by default doesn't really support framework like JavaScript like you can do with Sveltekit, React & Vue. So I need to rethink my way of how I wanted to structure this project. Astro explains in their docs that if you want to use client-side JavaScript you can include components from Svelte, React or Vue. I have installed the astro/svelte package. This gives Astro the ability to render and user Svelte components. This makes my life pretty easy. I can just copy current components from the Sveltekit project and paste it in Astro and include it in the template.

Here you can see a screenshot of the folder structure. In the components folder nests a Svelte component which can be included in the Astro template.

<img src="https://github.com/luukbrauckmann/sprint-15-l1/assets/47314813/ad3bce07-c343-48ef-8c49-89e1d6208afb" width="200" alt="Svelte component"/>

You can import the Svelte component in an Astro template like this

```js
---
import Dashboard from '../components/Dashboard.svelte'
---

<Dashboard />
```

## <img src="https://github.com/luukbrauckmann/sprint-15-l1/assets/47314813/5baef5ca-7f10-49b9-8a66-49ce10e9970e" alt="DatoCMS" width="24" height="24"> DatoCMS

To establish a connection with DatoCMS. I need to store environment variables in a .env file of the api access key. For making requests I have put a reusable fetch function in a separate file in the libs folder.

![image](https://github.com/luukbrauckmann/sprint-15-l1/assets/47314813/9fd74d0d-c28f-43d8-a600-d91280f722b0)

The datocms.js file contains the following function. This exports a reusable function which does a request to DatoCMS with all the correct settings.

```js
export const get = (query) => fetch('https://graphql.datocms.com/', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    Accept: 'application/json',
    Authorization: `Bearer ${import.meta.env.DATOCMS_API_KEY}`,
  },
  body: JSON.stringify({ query }),
}).then((response) => response.json())
```

## <img src="https://github.com/luukbrauckmann/sprint-15-l1/assets/47314813/5f9d80ab-6561-43d0-a4ac-9335c2c367b8" alt="Supabase" width="24" height="24"> Supabase

To establish a connection with Supabase. I need to store environment variables in a .env file of the api access keys. For making requests I have put a reusable fetch function in a separate file in the libs folder.

![image](https://github.com/luukbrauckmann/sprint-15-l1/assets/47314813/9fd74d0d-c28f-43d8-a600-d91280f722b0)

Supabase works a bit different than DatoCMS. Supabase has their own REST-API package. This makes it really easy to set up like you can see here below.

```js
import { createClient } from '@supabase/supabase-js'

export const supabase = createClient(import.meta.env.NEXT_PUBLIC_SUPABASE_URL, import.meta.env.NEXT_PUBLIC_SUPABASE_ANON_KEY)
```