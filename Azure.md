# Managed Istio add-on

* ingress, namespaces and TLS secrets
  * cross namespace / permissions
 
# AKS

* incidents involving
  * node updates
  * control plane

* istio.io/rev == explicit / useful for canary upgrades

overlaying ConfigMap

prepare config N+1

planned maintenance AKS

disruption budgets - early termination of pods

node pool snapshots

# Security Recommendations ???

Although not specifically Istio related, what about:

* networkpolicies 

* egress?
* looks like there are no default blocking policies
