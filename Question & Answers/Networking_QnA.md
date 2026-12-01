# DevOps Tools Q&A

Answers are hidden by default - click a question to reveal the answer.

---

# Networking

## Basic Level

<details>
<summary>1. What is the difference between a public and a private subnet?</summary>

A public subnet has a route to an Internet Gateway, and resources need a public address and suitable security rules to receive internet traffic. A private subnet has no direct route from the internet; it can use a NAT Gateway for outbound access.

Example: Put a public load balancer in public subnets and application servers in private subnets.

</details>

<details>
<summary>2. What is the difference between TCP and UDP?</summary>

TCP establishes a connection and provides ordered, reliable delivery with retransmission. UDP sends independent datagrams without guaranteeing delivery or order, so it has less protocol overhead.

Example: HTTPS uses TCP, while DNS commonly uses UDP for queries and TCP for larger responses or zone transfers.

</details>

<details>
<summary>3. Which ports are used for HTTP and HTTPS?</summary>

HTTP uses TCP port 80 by default. HTTPS uses TCP port 443 by default; HTTP/3 uses QUIC over UDP port 443.

Example: A firewall rule for a standard HTTPS website usually allows inbound TCP 443.

</details>

<details>
<summary>4. How does HTTPS work?</summary>

The client and server negotiate TLS, the server proves its identity with a certificate, and they establish session keys. HTTP traffic is then encrypted and integrity-protected with those keys.

Example: A browser checks that the certificate is valid for the site's hostname before sending credentials.

</details>

<details>
<summary>5. How does DNS resolution work?</summary>

A client asks a recursive resolver, which returns a cached answer or queries DNS servers through the hierarchy: root, top-level domain, and authoritative server. The result is cached for its TTL.

Example: An A record maps api.example.com to an IPv4 address; an AAAA record maps it to IPv6.

</details>

<details>
<summary>6. How does DNS resolution work inside a Kubernetes pod?</summary>

The pod uses the DNS settings in its resolv.conf, typically pointing to the cluster DNS Service. CoreDNS resolves Kubernetes service names from cluster records and forwards external names to upstream DNS.

Example: A pod can reach a Service named orders in its namespace at orders, or at orders.shop.svc.cluster.local.

</details>

## Intermediate Level

<details>
<summary>1. How does kube-proxy handle Service networking?</summary>

kube-proxy watches Services and EndpointSlices, then programs node networking rules, commonly with iptables or IPVS, so traffic to a Service ClusterIP is sent to a ready backend pod. Some clusters use an eBPF data plane instead.

Example: Requests to ClusterIP:80 are distributed to the Service's ready pod IPs.

</details>

<details>
<summary>2. How does a load balancer route traffic?</summary>

A load balancer listens on a frontend address and port, checks backend health, and forwards each connection or request to a healthy target using its configured algorithm and rules. Layer 4 balances TCP or UDP connections; Layer 7 can route HTTP by host or path.

Example: api.example.com/payments can route to a payments service while api.example.com/catalog routes elsewhere.

</details>

<details>
<summary>3. How does a load balancer work in a multi-AZ setup?</summary>

Deploy the load balancer across multiple availability zones and register healthy targets in each zone. Health checks remove failed targets; cross-zone balancing can distribute requests across healthy targets in enabled zones.

Example: If one zone fails its health checks, traffic continues to targets in the remaining zones. Keep application capacity and dependencies available in those zones too.

</details>

<details>
<summary>4. How can a host with a static IP communicate with a private-subnet instance behind a multi-AZ load balancer?</summary>

Expose the service through a load balancer and allow only the host's static egress IP in the load balancer security rules. Keep backend instances private and allow traffic from the load balancer only. For private connectivity, use a VPN, peering, or a transit gateway with an internal load balancer.

Example: An internet-facing HTTPS load balancer accepts TCP 443 from one approved IP and forwards to private application targets.

</details>

<details>
<summary>5. What is the typical latency of a load balancer, and how do you investigate high latency?</summary>

There is no single typical value: latency depends on the load balancer type, region, TLS processing, rules, and target response time. Compare load balancer processing time with target response time, and examine p50, p95, and p99 latency, errors, connection counts, and health.

Example: If target response time rises with total latency, investigate the application or its dependencies; if only load balancer processing rises, inspect listener rules, connections, and capacity.

</details>

<details>
<summary>6. What services can be integrated with a CDN?</summary>

A CDN can cache and deliver static files and, when configured appropriately, dynamic or API responses. Origins commonly include object storage, web servers, application load balancers, and API gateways. Configure cache keys, TTLs, and invalidation carefully for dynamic content.

Example: Serve versioned JavaScript and image assets from object storage through a CDN, while forwarding uncached API requests to an API gateway.

</details>

<details>
<summary>7. How do you troubleshoot high latency in API Gateway?</summary>

Break latency into gateway integration time and backend time. Check request metrics, access logs, throttling, authorizer latency, DNS and network paths, and the downstream service or database. Compare by route and time window, then test a representative request.

Example: If integration latency is high only on one route, trace that route's application and database calls before changing gateway limits.

</details>

<details>
<summary>8. How do you isolate whether an incident is caused by the network, database, queue, or another dependency?</summary>

Trace a request end to end and compare latency, errors, and saturation at each dependency. Check connection failures and DNS first, then database query and pool metrics, queue depth and age, and downstream service timings. Correlate timestamps using a trace or request ID.

Example: Rising queue age with normal API and database latency points toward a slow consumer rather than a network outage.

</details>

## Advanced Level

<details>
<summary>1. DNS, load balancers, and instances look healthy, with no recent deployment. Where do you start the root-cause analysis?</summary>

Confirm the affected users, regions, routes, and time window. Compare client-side and server-side telemetry, then inspect DNS answers and TTLs, network path changes, connection saturation, firewall or security-rule changes, certificates, and upstream dependencies. Check provider events and compare a working region or path.

Example: A stale DNS record may affect one resolver population even when authoritative DNS and all targets appear healthy.

</details>

<details>
<summary>2. How do you identify whether high latency is in the application, network, infrastructure, or load balancer?</summary>

Use distributed traces and aligned timestamps. Compare request duration at the client, load balancer, application, and each dependency; review network retransmits and connection setup, plus CPU, memory, throttling, and health metrics. This separates time spent waiting in the network from time spent processing.

Example: Normal load balancer time but slow database spans points to the database path, not the listener.

</details>

<details>
<summary>3. Your system latency increased after a deployment. What do you check first?</summary>

Compare the release time with p95 and p99 latency, error rate, saturation, and dependency timings. Check changes to resource requests, connection pools, queries, timeouts, and routing. If customer impact is significant, roll back or disable the change while investigating.

Example: A smaller database connection pool can make requests queue after a release even when CPU remains low.

</details>

<details>
<summary>4. Redis latency spikes during peak traffic. How do you trace the root cause?</summary>

Check Redis command latency, CPU, memory, evictions, network throughput, connections, and slow-log entries. Correlate these with client pool saturation, request patterns, large values, hot keys, and cluster resharding. Compare Redis-side latency with application-observed latency.

Example: If Redis command latency is low but client latency is high, investigate network delay or exhausted client connections.

</details>
