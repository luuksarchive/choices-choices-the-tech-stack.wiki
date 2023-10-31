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

#### What's in it for the developers?

DatoCMS works through the GraphQL API. GraphQL is an easy way to query content. I think it's easy to use and very clear what data you're querying. 

#### What's in it for the content managers?

DatoCMS has a very minimal and simple ui. It is easy to understand and work with for content managers. You can customize the colors of the ui to match the color palette of the project. You have 3 tabs. Content, Media & Schema. I think that it's very clear for content manager where to find everything & will be a pleasant experience.

### <img src="https://github.com/luukbrauckmann/sprint-15-l1/assets/47314813/5f9d80ab-6561-43d0-a4ac-9335c2c367b8" alt="Supabase" width="16" height="16"> Why Supabase?

Supabase is a SQL database with all kinds of integrations. For me the most important thing is that it enables us to use real-time data.

#### What's in it for the users?

Supabase gives the ability to subscribe to real-time data. Users will get instant updates when the data changes. This will give keep them up to date with the latest statistics.

#### What's in it for the developers?

Fetching data with Supabase is very easy. They have an easy to user REST API. The downside is when you subscribe to real-time changes you have to manually update the dataset. Perhaps they can add some feature to their package in where they take care of that like Firebase does. You also have to create an input page where the stats keeper can input data, because Supabase is just a database with some features. They don't have an easy to use ui, like DatoCMS has & is not made for content managers.

#### What's in it for the content managers?

The developers have to create a ui where the stats keeper can input data. This means that they can make it exactly to the stats keepers liking. This can be a very pleasant experience for them.

### <img src="https://github.com/luukbrauckmann/sprint-15-l1/assets/47314813/ae8aeedc-1bf6-46f7-ae1a-ca3031770ebe" alt="Vercel" width="16" height="16"> Why  Vercel?

Vercel is a simple fully featured hosting platform. It provides continuous deployment which I don't have to set op. They just do that automatically for me. I can also integrate Supabase into Vercel. This integration syncs all the environment variables automatically.

#### What's in it for the users?

Vercel allows for server-side rendered websites. This reduces the loading time by a lot compared to client-side frameworks. Vercel also allows for speed insights which de developers can use to eliminate bottlenecks. This will improve overal user experience.

#### What's in it for the developers?

Vercel is a fully featured platform. There are a lot of functions and services they provide. In my case one really surprising feature they apparantly have are integrations with other services. In my case an integration with Supabase. This gave me the ability to connect Supabase to Vercel. This automatically syncs the environment variables. This is such a small, but extremely handy feature. Vercel also connects to GitHub and automatically deploys the website whenever there is a new version in the main branch. They also create test versions for different branches in which you can live test and add comments via an overlay they provide.

## Projectboard

Last sprint we reflected on our use of the projectboard. We talked about how we could improve it and i've looked into some ways to organize it better. We want to work with epics & stories. I've found out on the internet after some investigating that you can use [milestones](https://github.com/luukbrauckmann/sprint-15-l1/milestones) in GitHub as epics and then link [issues](https://github.com/luukbrauckmann/sprint-15-l1/issues) to the milestones as stories & tasks.