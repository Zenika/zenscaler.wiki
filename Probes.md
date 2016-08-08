zscaler is not a monitoring tool: in the best case, probe data should be sourced from a *real* monitoring solution and not from the target. Still, some interesting implementations are built-in.

Probes are defined under the 

### Swarm
Prefixed by `swarm`. Uses the docker API to query the socket specified by `endpoint`. Use the label provided by `docker-compose`.

* `swarm.cpu_average`: average CPU usage across all service containers
  + `target` (shared parameter) specify the name of the service as tagged in the orchestrator under the `com.docker.compose.service` label.

### Prometheus
Prefixed by `prom`

### HAproxy
Prefixed by `hap`. Subtyped with `frontend`, `backend` or `servers`. See [complete documentation](https://cbonte.github.io/haproxy-dconv/configuration-1.5.html#9.1).

#### Examples 
* `hap.backend.rtime` provide the average response time in ms over the 1024 last requests
