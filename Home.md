# Data Platform Lab

Practical build guides and evidence for the personal Hyper-V, RHEL and Kubernetes lab. This Wiki is the documentation home; executable configuration remains in the [source repository](https://github.com/Sabareh/data-platform-lab).

## Current status

The cluster now has one control plane and two workers, all verified Ready. Calico is available, and worker-to-worker Pod HTTP, DNS and Service tests passed. The temporary test namespace was deleted (user-confirmed). The supporting GitHub runner/local registry VM remains planned.

## Guides and evidence


- [Windows Git and GitHub foundation](https://github.com/Sabareh/data-platform-lab/wiki/01-repository-foundation)
- [Hyper-V network foundation](https://github.com/Sabareh/data-platform-lab/wiki/02-hyperv-network)
- [RHEL installation media and first VM](https://github.com/Sabareh/data-platform-lab/wiki/03-rhel-control-plane-vm)
- [First boot, networking, SSH and package access](https://github.com/Sabareh/data-platform-lab/wiki/04-rhel-first-boot)
- [Preparing the first RHEL Kubernetes node](https://github.com/Sabareh/data-platform-lab/wiki/05-kubernetes-node-preparation)
- [CI and local registry plan](https://github.com/Sabareh/data-platform-lab/wiki/06-ci-and-registry-plan)
- [Control-plane bootstrap and Calico networking](https://github.com/Sabareh/data-platform-lab/wiki/07-control-plane-and-calico)
- [First worker VM](https://github.com/Sabareh/data-platform-lab/wiki/08-first-worker-vm)
- [Second worker and worker-to-worker tests](https://github.com/Sabareh/data-platform-lab/wiki/09-second-worker-vm)
- [Progress and evidence register](https://github.com/Sabareh/data-platform-lab/wiki/progress)
- [Screenshot evidence index](https://github.com/Sabareh/data-platform-lab/wiki/screenshots)

The screenshot index contains 51 reviewed images. Historical failures and intermediate states are labelled; credentials and join tokens are excluded.

## Maintaining this Wiki

Edit pages here, or clone `https://github.com/Sabareh/data-platform-lab.wiki.git`. Keep verified results separate from planned steps and review screenshots before publishing.

