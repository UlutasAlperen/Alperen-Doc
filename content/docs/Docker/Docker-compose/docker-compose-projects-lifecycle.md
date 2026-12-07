---
title: "Docker Compose Projects Lifecycle"
weight: 6
---
# Project Lifecycle

We've now used all the core Docker Compose lifecycle commands: `up`, `down`, `start`, `stop`. Each command affects a different subset of project resources, from images and containers to the default network and host files.

A few things worth noticing as you click around:

- **`stop` pauses, `down` removes.** After `stop`, the containers and the `app_default` network still exist, so `start` (or `up`) brings back the _exact same_ containers with the same IDs (the hash values).
    
    After `down`, both the containers and the default network are _gone_. `start` then has nothing to resume; you have to run `up` again to create brand new containers with fresh IDs.
    
- **Images stay cached.** The first `up` pulls `nginx` and `redis` onto the host, and `down` leaves those cached images alone. That's why, in the real world, you'll find that subsequent `up` runs are faster.
    
- **Host files are unharmed.** Files on the host machine, like `compose.yaml` and `index.html`, are not removed by `stop` or `down`. The fact that they're bind-mounted into containers doesn't make them removable.