# Assessment: Services and Networking

<details>
<summary><strong>1. A Service exists, but clients receive no endpoints. What do you inspect?</strong></summary>

Check the Service selector against Pod labels, confirm the Pods are in the same namespace and ready, and inspect EndpointSlices: `kubectl get svc,endpointslices -n <namespace>`.
</details>

<details>
<summary><strong>2. Explain `port` and `targetPort` on a Service.</strong></summary>

`port` is the stable Service port clients use. `targetPort` is the port on selected Pods that receives the traffic.
</details>

<details>
<summary><strong>3. Does an Ingress resource alone provide external access?</strong></summary>

No. An Ingress controller must implement it, and DNS, load balancer, Service, ready endpoints, and possibly TLS configuration must be correct.
</details>

<details>
<summary><strong>4. A NetworkPolicy is applied but traffic is unchanged. What is a likely reason?</strong></summary>

The cluster's CNI may not enforce NetworkPolicy, or the policy may not select the intended Pods or direction. Verify plugin capability and selectors.
</details>

<details>
<summary><strong>5. A pod cannot resolve `api` but can reach a known Pod IP. What layer do you investigate?</strong></summary>

Cluster DNS and namespace/service naming. Check the CoreDNS Pods and Service, DNS policy, query name, and relevant network policy for DNS traffic.
</details>
