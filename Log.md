Project log
===========

Timeline
--------

1. See what's available on the market regarding auto-scalers
2. Deploy RancherOS on amazon EC2 using Ansible and PXE
3. Deploy DC/OS

Tech stack overview
-----------------

### Roles

- Bare stuff: AWS, baremetal, DO, VMs
- OSs: RancherOS, CoreOS, DC/OS, debian, CentOS 7
- Deployment: Ansible
- Infra management: Rancher, Apache Meso, Kuberneties, Docker swarm
- Service management: etcd, zookeeper
- Task management/Scheduler: Marathon, Tectonic
- Proxy: træfik, HAProxy, nginx
- Storage: [Torus]


### Affinity stack

- CoreOS+Kubernetes+etcd

### Other scaler to learn from
- [Autoscaler based on Marathon (DC/OS)](https://github.com/mesosphere/marathon-autoscale)
- [SwarmScale](https://github.com/ankushagarwal/global-hack-day-3/tree/master/scaleswarm)

Ideas
-----

- Docker Swarm allows affinity, to be correlated with resources use?


Other resources
--------------

- [The end of pets](https://www.factual.com/blog/docker-mesos-marathon-and-the-end-of-pets)
