+++
date = '2026-12-17T13:47:03-08:00'
draft = false
title = 'My Slop-fork of Miniflux on Cloudflare'
+++

I wanted to run [miniflux](https://miniflux.app/) on Cloudflare. I considered just using a Cloudflare container, but that would have been frustrating because I needed a postgresql database running as well and that's a lot to manage.

I thought to myself -- couldn't I just slop-fork miniflux to run on native Cloudflare primitives (workers + D1)?

So I powered up my [orb](https://ampcode.com) and pointed it at the problem. Astra 6.3 basically solved it in one-shot.

I did some follow up to fix a few bugs:
- My OPML export from my other running instance of miniflux wasn't importing correctly
- Some queries were taking several round trips to the database, so I asked astra to clean it up.

And then I followed up with a feature:
- For blogs/sites without an RSS feed, I want to be able to use [Workers AI](https://www.cloudflare.com/products/workers-ai/) to check if there's a new post and then format it correctly for ingestion. This worked one-shot on a few blogs I tried.

Basically, if you want to slop fork something for your own use, try it!

https://github.com/CamdenClark/cloudflare-miniflux
