# Data Platform Lab

Practical build guides and evidence for the personal Hyper-V, RHEL and Kubernetes lab. This Wiki is the documentation home; executable configuration remains in the [source repository](https://github.com/Sabareh/data-platform-lab).

## Current status

The control plane and Calico are ready, both CoreDNS Pods are Running, and Pod DNS tests succeeded. The first worker is running RHEL 9.8 with fixed 5 GB RAM and two CPUs. Its network is repaired, clock synchronised and Red Hat registration complete; package updating is in progress. Kubernetes join remains pending.

## Guides and evidence


- [Windows Git and GitHub foundation](https://github.com/Sabareh/data-platform-lab/wiki/01-repository-foundation)
- [Hyper-V network foundation](https://github.com/Sabareh/data-platform-lab/wiki/02-hyperv-network)
- [RHEL installation media and first VM](https://github.com/Sabareh/data-platform-lab/wiki/03-rhel-control-plane-vm)
- [First boot, networking, SSH and package access](https://github.com/Sabareh/data-platform-lab/wiki/04-rhel-first-boot)
- [Preparing the first RHEL Kubernetes node](https://github.com/Sabareh/data-platform-lab/wiki/05-kubernetes-node-preparation)
- [CI and local registry plan](https://github.com/Sabareh/data-platform-lab/wiki/06-ci-and-registry-plan)
- [Control-plane bootstrap and Calico networking](https://github.com/Sabareh/data-platform-lab/wiki/07-control-plane-and-calico)
- [First worker VM](https://github.com/Sabareh/data-platform-lab/wiki/08-first-worker-vm)
- [Progress and evidence register](https://github.com/Sabareh/data-platform-lab/wiki/progress)
- [Screenshot evidence index](https://github.com/Sabareh/data-platform-lab/wiki/screenshots)

The screenshot index contains 33 reviewed images. Historical failures and intermediate states are labelled; credentials and join tokens are excluded.

## Maintaining this Wiki

Edit pages here, or clone `https://github.com/Sabareh/data-platform-lab.wiki.git`. Keep verified results separate from planned steps and review screenshots before publishing.

