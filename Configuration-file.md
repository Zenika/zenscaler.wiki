# How to configure zscaler ?

## Available probes

### Swarm
Prefixed by `swarm`.

* `swarm.cpu_average`: average CPU usage across all service containers

### HAproxy
Prefixed by `hap`. Subtyped with `frontend`, `backend` or `servers`. See [complete documentation](https://cbonte.github.io/haproxy-dconv/configuration-1.5.html#9.1).

#### Examples 
* `hap.backend.rtime` provide the average response time in ms over the 1024 last requests
