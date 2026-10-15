# Data Platform Lab

Practical build guides and evidence for the personal Hyper-V, RHEL and Kubernetes lab. This Wiki is the documentation home; executable configuration remains in the [source repository](https://github.com/Sabareh/data-platform-lab).

## Current status

The first worker has joined the Kubernetes cluster. Both nodes are reported Ready. Cross-node HTTP in both directions, internal/external DNS and worker-only Service routing passed; the temporary test namespace was deleted. RHEL updates and persistent swap disablement are complete. The second worker and supporting GitHub runner/local registry VM remain planned.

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

The screenshot index contains 39 reviewed images. Historical failures and intermediate states are labelled; credentials and join tokens are excluded.

## Maintaining this Wiki

Edit pages here, or clone `https://github.com/Sabareh/data-platform-lab.wiki.git`. Keep verified results separate from planned steps and review screenshots before publishing.

