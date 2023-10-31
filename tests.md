# 🧪 Tests

## <img src="https://github.com/luukbrauckmann/sprint-15-l1/assets/47314813/6f3040e5-5591-4db9-b3bd-eff87a92b86a" alt="Bun" width="24" height="24"> Bun vs <img src="https://github.com/luukbrauckmann/sprint-15-l1/assets/47314813/faeae0b2-4d6e-4d2a-8db5-2a881496b53a" alt="NodeJS" width="24" height="24"> NodeJS

I've tried to test the performance difference between Bun & Node. Unfortunately I'm not able to find a reliable way to test the difference in performance. I've tried testing with Puppeteer, but I find it difficult to understand so I'll leave it for now and maybe look at it in the future or find another way.

### Testing install script

Here I ran an install script. NPM on the left en Bun to the right. It seems they almost have the same speed.

![image](https://github.com/luukbrauckmann/sprint-15-l1/assets/47314813/51e6318c-cb8a-41a9-a951-ce8d7d70152c)


## <img src="https://github.com/luukbrauckmann/sprint-15-l1/assets/47314813/c71483a3-babf-4461-a4ff-9e02738e2600" alt="Astro" width="24" height="24"> Astro

Astro is easy to use. Maybe too easy. One problem I immediately stumbled upon was the thing that I was curious about in Astro. My question before I started to use Astro was how client-side JavaScript would work. Would it work same-ish as in Svelte? The answer is NO. Astro has by default no client-side JavaScript. You can use vanillaJS, but that would make my life as a developer very hard. I found out that Astro uses framework components for client-side scripting. They support Svelte & so I just installed their Svelte package and added it to the settings. Dropped in the Svelte component and it works like it should. Very easy. However, if you're planning to use Astro with Svelte you might as well just use SvelteKit. SvelteKit gives you way more features and abilities compared to Astro. The performance difference is so minimal.