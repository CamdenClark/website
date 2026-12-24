+++
date = '2026-12-23T00:00:00-08:00'
draft = false
title = 'Cloudflare Dynamic Workers is Expensive for Codemode'
+++

Codemode is how lots of agents work nowadays. The agent writes code and executes its tools using that code.

Cloudflare has a few different ways of implementing this. You can spin up a full VM and run sandboxed code in there. Another option is using [Dynamic Workers](https://developers.cloudflare.com/dynamic-workers/) which are basically workers you can route requests through that are dynamically created on the fly. They are much lighter weight than full VMs and use the same V8 isolate environment as normal Cloudflare Workers.

The Workers Paid plan [includes 1,000 Dynamic Worker creations per month, then charges $0.002 per additional creation](https://developers.cloudflare.com/dynamic-workers/pricing/#dynamic-workers-created-daily). This pricing is great for deploying vibe coded apps for customers, for example. Because then you can easily deploy the app and the usage is priced like normal Workers.

But for code mode, the agents are going to be creating new Dynamic Workers all over the place. Easily a single agent run could have hundreds of executions. This is a non-trivial cost on top of inference and makes it very difficult to control cost for many use cases. If you're using something like Deepseek Flash it can even eclipse the cost of inference.

There needs to be a pricing change here to support a broader set of use cases. Or there needs to be a more lightweight code execution tool in Workers that avoids these costs. This feels possible to me, potentially with [Pydantic Monty](https://github.com/pydantic/monty).
