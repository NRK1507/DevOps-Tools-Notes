# Services and Networking

Each Pod receives an IP from the cluster network, but Pods are replaceable. A Service gives a stable virtual address and DNS name to a set of matching Pods. The network implementation (CNI) provides Pod networking; kube-proxy or an eBPF-based replacement programs Service routing, depending on the cluster.

## Services and endpoints

| Type | Reachability | Common use |
| --- | --- | --- |
| ClusterIP | Internal to the cluster by default | Service-to-service calls |
| NodePort | A port on each node | Limited use, often lab or special edge cases |
| LoadBalancer | External load balancer when supported by the environment | Public or private entry point |
| ExternalName | DNS alias to an external name | Specific DNS integration cases |

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web
  namespace: demo
spec:
  selector:
    app: web
  ports:
    - name: http
      port: 80
      targetPort: 8080
  type: ClusterIP
```

`port` is the Service port; `targetPort` is the port on the selected Pod. The Service selector must match Pod labels. Named `targetPort` values can help keep Service config readable when container ports change.

```bash
kubectl get svc,endpointslices -n demo
kubectl describe service web -n demo
kubectl get pods -l app=web -n demo --show-labels
kubectl run netcheck --rm -it --image=curlimages/curl --restart=Never -n demo -- curl -v http://web
```

If a Service has no usable EndpointSlices, check its selector, labels, Pod readiness, and namespace before checking firewalls.

## DNS and request path

A Service is normally discoverable by its DNS name, for example `web.demo.svc.cluster.local`; Pods in the same namespace can often use `web`. A typical external HTTP path is client → DNS/load balancer → Ingress or Gateway implementation → Service → ready Pod endpoint. A timeout and a DNS lookup failure point to different layers. Trace the path one hop at a time.

## Ingress and Gateway

Ingress defines HTTP/HTTPS routing rules, but it does not implement a load balancer by itself: an Ingress controller must be installed and configured. TLS termination, annotations, supported features, and external IP provisioning are controller-specific. The Kubernetes Gateway API is a newer, more expressive option when supported by the platform; confirm which API your cluster team standardizes on.

```bash
kubectl get ingress -A
kubectl describe ingress <name> -n <namespace>
kubectl get gateway,httproute -A
kubectl get svc -A
```

**Important:** Verify the route, referenced Service port, ready endpoints, TLS secret, controller events, DNS, and cloud load balancer health. Creating an Ingress object alone does not publish an application.

## NetworkPolicy and CNI

NetworkPolicy selects Pods and describes allowed ingress or egress. It only has effect if the installed network plugin enforces it. A default-deny policy can isolate traffic; add deliberate DNS and application allows before enabling it so services do not lose required paths.

```bash
kubectl get networkpolicy -A
kubectl describe networkpolicy <name> -n <namespace>
kubectl get pods -n kube-system -o wide
```

A broken Pod-to-Pod path may be due to selectors, policy rules, CNI health, routes, MTU, DNS, or node firewall rules. Use approved diagnostics and avoid installing a new CNI into a production cluster as an ad hoc fix.

**Less frequent reference:** `kubectl port-forward` creates a temporary local tunnel for debugging; it is not a production exposure method. `kubectl proxy` provides API proxying for local access and should be treated as an authenticated administrative path.
