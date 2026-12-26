+++
title = "Self-hosting a media server with Jellyfin"
date     = 2025-08-19
updated  = 2026-12-25

[extra]
repo_view = true
+++

## Overview

{{ figure(src="/images/jellyfin.png", alt="Jellyfin's web interface.", caption="Jellyfin's desktop web interface.") }}

I have a huge collection of movies and shows on my PC. [Jellyfin](https://jellyfin.org/) is a _media server_ I've been using that makes everything accessible through a clean interface complete with cover art, synposes, review scores, and cast members!

The server is discoverable from any device connected to your network, and there are even [dedicated apps](https://jellyfin.org/downloads/clients/) for desktop, mobile, and smart TVs. Jellyfin remembers your watchtime throughout a movie or show, so I frequently start watching on my phone and pick it back up on my TV.

> I quit streaming services after one of my favorite bands [removed their music from Spotify](https://variety.com/2025/music/news/king-gizzard-and-the-lizard-wizard-pulls-music-off-spotify-1236470802/) and brought the company's sketchy ethics to my attention. Platforms like Netflix also [delist titles with little warning](https://www.whats-on-netflix.com/leaving-soon/whats-leaving-netflix-in-september-2025/).
>
> I got tired of the pay-to-rent system where the user owns nothing, access can be revoked, and the rich get richer. Now I preserve all my favorite media at zero cost, and Jellyfin is the cherry on top.

## Jellyfin's features

Jellyfin is great to use and works the same on all devices. Since my server is limited to my local network, streaming speeds feel near instantaneous.

As long as your media is [organized properly](https://jellyfin.org/docs/general/server/media/movies/), Jellyfin automatically fetches metadata for all your movies and shows from an online database. The best parts are the cast lists and review scores. This is by far my favorite feature! 🐤

{{ figure(src="/images/jellyfin-movie.png", alt="A movie and its metadata.", caption="Jellyfin fetches all types of metadata for each movie.") }}

Jellyfin has dedicated clients for various platforms. The Chromecast client is WAY better than preparing a USB drive for watching a movie on the living room TV. I would know!

There is also support for other media types! I use Jellyfin to stream music and funny YouTube videos that I've downloaded. There is also a plugin for sharing e-books, audiobooks, and comics, which I'm tempted to try out.

## Networking improvements

Feel free to skip the rest of this post. I always find something to complain about! Jellyfin is awesome, and I highly recommend it. The following is just a cool intro to some computer networking.

When I first set up the server, the initial network address was `192.168.1.159:8096`... which is neither sexy nor easy to remember. I wanted to make it accessible by typing something like `jellyfin.local`!

### A human-readable address using DNS

Luckily, my router supports adding custom entries into the [Domain Name System](https://en.wikipedia.org/wiki/Domain_Name_System) (DNS). I added an entry that redirects local requests to `jellyfin.local` to the server's IP address at `192.168.1.159`. With DNS configured, the address becomes `jellyfin.local:8096`.

This is a huge improvement, but the port number is still there! I guess DNS doesn't support binding domain names to specific ports. We'll need another mechanism to eliminate the port number from the address.

### Using a reverse proxy

A [reverse proxy](https://en.wikipedia.org/wiki/Reverse_proxy) is one approach to getting rid of that pesky port part. The proxy server acts as an intermediate step between the client and the Jellyfin server. I chose [Caddy](https://caddyserver.com/), which is incredibly customizable and has many different networking capabilities.

I decided to set up Caddy on my Raspberry Pi I set it up with Caddy's [reverse proxy guide](https://caddyserver.com/docs/quick-starts/reverse-proxy). I also re-configured my DNS settings to make requests to `jellyfin.local` and `pi.local` to direct to the Pi, rather than to the PC hosting the Jellyfin server. It'll make sense in a sec!

Here is my Caddy config file:

```bash
# ~/Caddyfile
jellyfin.local {
	# Handle error codes 5XX
	handle_errors 5xx {
		respond "Error: {err.status_code} {err.status_text}. -> Is the Jellyfin server up?"
	}

	# Generic error handling
	handle_errors {
		respond "RIP BOZO. Error: {err.status_code} {err.status_text}"
	}

	reverse_proxy 192.168.1.159:8096 # the Jellyfin server address!
}

pi.local {
	respond "Hello from the pi :3"
}
```

Caddy can respond to an incoming HTTP request dynamically, depending on if the request was for `jellyfin.local` or `pi.local`. For `pi.local` requests, Caddy just returns a string. However, for `jellyfin.local` requests, Caddy will serve the Jellyfin server to the client!

Now, the server address is effectively `jellyfin.local`. The router's DNS directs the request to the Pi, where it is processed by Caddy, which serves the PC-hosted media server back to the client.

## Into the future

I'm very happy with Jellyfin, and I can't wait to grow my film collection!

Eventually, the reverse proxy and media server will live on a dedicated machine. The Pi will be my testing ground for hosting a reverse proxy, file server, and media server simultaneously. Stay tuned!
