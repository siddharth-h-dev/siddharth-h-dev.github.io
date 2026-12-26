---
title: ISP Problems
layout: post
---

Hello. This is my first post!

When I was setting up my [Homelab](https://github.com/siddharth-h-dev/flask-intranet), I came across a few constraints because of my ISP. For most homelabbers, their ISP does not seem to be a problem. But for me, somehow, they're super restrictive.

Here are the problems I have with my ISP:-

1. **Their gateway has no bridge mode**: Even other ISPs in my area has this option. Apparently to even get a chance at this i would have to go through many layers of customer care calls. And because my ISP uses CGNAT (Up next), my setup now has TRIPLE NAT.
2. **CGNAT**: Many ISPs in my country tend to implement this. Basically, instead of exposing my gateway directly to the internet, they decided to keep it behind another layer of NAT. So i have 3 layers of NAT:-
  - CGNAT
  - ISP Gateway NAT
  - NAT by my firewall.
  It also restricts me from exposing ports. so WireGuard, Mail servers, etc. wont work unless I use smth like Cloudflare Tunnels. I hated this because I was confused won why my WireGuard setup wasn't working.
3. **Buggy Gateway**: The gateway seems to forget its admin password after an update, even if its just the default one. So a few weeks after setting up the thing, you would need to FACTORY RESET it to access the web gui again. When i first set it up, I had to factory reset. After a few months, the password I set didnt work, so its a basic-configurable brick unless i factory reset it AGAIN.

So yeah, a restrictive ISP is not good. Hopefully I can use a less restrictive one in the future. But for now, I have to build the homelab around these limitations. But it's manageable. Stay tuned for more.
