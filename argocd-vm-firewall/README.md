# VM distributed firewall demo

This demo creates one Ubuntu VM, installs Apache, and exposes HTTP (80) and
SSH (22) through a VirtualMachineService LoadBalancer. The webpage describes
the configured firewall rule; it does not read live policy status.

The NSX SecurityPolicy drops direct ingress to the VM from:

- `172.30.0.0/16`: the VPC private range reported by `NetworkInfo`.
- `172.31.0.32/27`: the currently allocated pod subnet.

The rule does not cover other internal ranges that may be added later. Check
`NetworkInfo` and the namespace's SubnetSets before deploying, and update
the rule and webpage if those ranges change. Existing NSX policies and their
precedence can also affect the result.

**SSH is not restricted to a specific external client IP in this version.**
The NSX LoadBalancer may translate client source addresses, and its behavior
has not yet been verified. The rule only drops traffic whose source is in
the two listed ranges; it does not enforce that HTTP or SSH must use the
LoadBalancer. A VPC client reaching the LoadBalancer may also be seen at the
VM as the LoadBalancer rather than as its original source. Do not treat
this demo as a complete security boundary.

## Deploy

The `kim-prod-x4tqc` destination and namespace, VM image, class, storage
policy, DNS settings, NSX SecurityPolicy and LoadBalancer support must be
available. Cloud-init requires access to the Ubuntu package repositories.

The VM references the `argocd-vm-firewall-bootstrap-secret` Secret and its
`vmware-passwd` key. Provision the Secret before syncing using an approved
secret-management workflow. The local `Bootstrap-Secret.yaml` contains a
password hash and is excluded from Argo CD's source, but is **not**
automatically ignored by Git. Do not commit credentials or password hashes.

Push the non-secret manifests, create the Application in the Argo CD
installation namespace, and sync it:

```bash
kubectl apply -n <argocd-namespace> -f argocd-vm-firewall/argocd-vm-application.yaml
```

The firewall policy uses an earlier sync wave than the VM. Wave ordering
alone does not guarantee NSX has enforced it before the VM receives traffic.

## Verify

```bash
kubectl get vm firewall-web -n kim-prod-x4tqc
kubectl get virtualmachineservice firewall-web-lb -n kim-prod-x4tqc -o yaml
kubectl describe securitypolicy firewall-web-block-vpc -n kim-prod-x4tqc
kubectl get networkinfo kim-prod-x4tqc -n kim-prod-x4tqc -o yaml
kubectl get subnetsets -n kim-prod-x4tqc -o wide
```

Once the LoadBalancer is ready, open its HTTP address in a browser. On the
VM, check `sudo cloud-init status --long` and
`/var/log/cloud-init-output.log` if the page is unavailable.

From a host with a source address in either listed range, test the VM's
private IP directly; HTTP, SSH and ping should be blocked. Separately test
the LoadBalancer from an external host. Check the policy's status and NSX
rule counters: a failed connection alone does not prove a firewall drop.
Existing connections and other NSX rules can affect results.

When finished, remove the demo resources and any separately managed Secret.
Deleting the VM also deletes its VM data.
