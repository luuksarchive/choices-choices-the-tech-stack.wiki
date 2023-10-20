# 🔍 Analysis

For this sprint we are told to fully switch up our tech-stack. The purpose of this assignment is to get familiar with different kind of tools and learn to adapt & master them as fast as possible.

## My tech-stack

For my tech-stack I've chosen the next tools:

| Tool        | Type                      | Website                  |
| ----------- | ------------------------- | ------------------------ |
| <img src="https://github.com/luukbrauckmann/sprint-15-l1/assets/47314813/6f3040e5-5591-4db9-b3bd-eff87a92b86a" alt="Bun" width="16" height="16"> Bun      | JavaScript Runtime        | https://bun.sh/          |
| <img src="https://github.com/luukbrauckmann/sprint-15-l1/assets/47314813/c71483a3-babf-4461-a4ff-9e02738e2600" alt="Astro" width="16" height="16"> Astro    | Frontend Framework        | https://astro.build/     |
| <img src="https://github.com/luukbrauckmann/sprint-15-l1/assets/47314813/5baef5ca-7f10-49b9-8a66-49ce10e9970e" alt="DatoCMS" width="16" height="16"> DatoCMS  | Content Management System | https://www.datocms.com/ |
| <img src="https://github.com/luukbrauckmann/sprint-15-l1/assets/47314813/5f9d80ab-6561-43d0-a4ac-9335c2c367b8" alt="Supabase" width="16" height="16"> Supabase | Database                  | https://supabase.com/    |
| <img src="https://github.com/luukbrauckmann/sprint-15-l1/assets/47314813/ae8aeedc-1bf6-46f7-ae1a-ca3031770ebe" alt="Vercel" width="16" height="16"> Vercel   | Hosting                   | https://vercel.com/      |

### <img src="https://github.com/luukbrauckmann/sprint-15-l1/assets/47314813/6f3040e5-5591-4db9-b3bd-eff87a92b86a" alt="Bun" width="16" height="16"> Why Bun?

Bun is a new JavaScript Runtime. It's a drop in replacement for NodeJS so there shouldn't be any issues. Bun claims to be over 4 times faster than NodeJS. The difference is that NodeJS runs on Chrome's v8 Engine. Bun runs on Apple's JavaScriptCore Engine which they claim is way more optimised compared to Chrome's v8 Engine.

#### What's in it for the users?

The users may experience faster response from the server.

#### What's in it for the developers?

The developers may experience faster response from the local server & faster compile time.

### <img src="https://github.com/luukbrauckmann/sprint-15-l1/assets/47314813/c71483a3-babf-4461-a4ff-9e02738e2600" alt="Astro" width="16" height="16"> Why Astro?

Astro is a server first framework. It is super fast and I like the way the framework works. With the file based routing and there is by default no JavaScript. I'm most curious about how you can implement client side JavaScript to be able to subscribe to websockets for example.

#### What's in it for the users?

Astro is very lightweight, so the users wil experience faster rendering time.

#### What's in it for the developers?

Astro is super simple & you can easily migrate Sveltekit components to Astro with the astro/svelte library. 

### <img src="https://github.com/luukbrauckmann/sprint-15-l1/assets/47314813/5baef5ca-7f10-49b9-8a66-49ce10e9970e" alt="DatoCMS" width="16" height="16"> Why DatoCMS?

I've chosen DatoCMS, because a company where I've applied for an internship uses DatoCMS. I think it would be fun to try it out.

### <img src="https://github.com/luukbrauckmann/sprint-15-l1/assets/47314813/5f9d80ab-6561-43d0-a4ac-9335c2c367b8" alt="Supabase" width="16" height="16"> Why Supabase?

Supabase is a SQL database with all kinds of integrations. For me the most important thing is that it enables us to use real-time data.

### <img src="https://github.com/luukbrauckmann/sprint-15-l1/assets/47314813/ae8aeedc-1bf6-46f7-ae1a-ca3031770ebe" alt="Vercel" width="16" height="16"> Why  Vercel?

Vercel is a simple fully featured hosting platform. It provides continuous deployment which I don't have to set op. They just do that automatically for me. I can also integrate Supabase into Vercel. This integration syncs all the environment variables automatically.

## Projectboard

Last sprint we reflected on our use of the projectboard. We talked about how we could improve it and i've looked into some ways to organize it better. We want to work with epics & stories. I've found out on the internet after some investigating that you can use [milestones](https://github.com/luukbrauckmann/sprint-15-l1/milestones) in GitHub as epics and then link [issues](https://github.com/luukbrauckmann/sprint-15-l1/issues) to the milestones as stories & tasks.