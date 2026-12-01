# Docker Q&A

Questions are segregated by level. Answers are hidden by default — click the question to reveal the answer.

---

## Basic Level

<details>
<summary>1. What is a Docker image?</summary>

→ Docker images act as a set of instructions to build a Docker container, like a template.

→ Docker images also act as the starting point when using Docker.

→ An image is comparable to a snapshot in a virtual machine (VM) environment.

</details>

<details>
<summary>2. What is the difference between Docker Swarm and Kubernetes?</summary>

→ Scaling up and self-healing is not possible (or very limited) in Docker Swarm, which Kubernetes provides.

→ Kubernetes has a much larger ecosystem, richer scheduling, and better multi-node orchestration.

</details>

<details>
<summary>3. How are Docker and Kubernetes related?</summary>

→ Docker is used to create containers.

→ Kubernetes is used to manage (orchestrate) containers.

</details>

<details>
<summary>4. What is the use of Docker containers?</summary>

→ Containers are a form of operating system virtualization.

→ A single container might be used to run anything from a small microservice or software process to a larger application.

→ Inside a container are all the necessary executables, binary code, libraries, and configuration files.

</details>

<details>
<summary>5. Explain some of the commands in Docker.?</summary>

→ Pull an image from the Docker Hub.

<pre>
docker pull &lt;image_name&gt;
</pre>

→ Check if the Docker image has been pulled and is present in your system.

<pre>
docker images
docker images -q
</pre>

`docker images -q` returns only the image IDs.

→ Check the processes/images which are running.

<pre>
docker ps
</pre>

→ Check the processes/images which are active and inactive.

<pre>
docker ps -a
</pre>

→ Run an image in Docker.

<pre>
docker run &lt;image_name&gt;
</pre>

Example:
<pre>
docker run ubuntu
</pre>

→ Run an image in interactive mode.

<pre>
docker run -it &lt;image_name&gt; /bin/bash
</pre>

→ Remove an image.

<pre>
docker rmi &lt;image_ID&gt;
</pre>

Example:
<pre>
docker rmi 902ce6e15bff
</pre>

</details>

<details>
<summary>6. How do you run Docker?</summary>

→ Use the `docker run` command with the image name.

<pre>
$ docker run image_name
</pre>

</details>

<details>
<summary>7. Docker command to view a particular image if the container is stopped?</summary>

→ Use `docker ps -a` to list all containers including the stopped ones.

<pre>
$ docker ps -a
</pre>

</details>

<details>
<summary>8. Docker command to return to the live data stream of the container?</summary>

→ Use `docker stats` to see live resource usage of running containers.

<pre>
$ docker stats
</pre>

</details>

<details>
<summary>9. Docker command to check logs?</summary>

→ Use `docker logs` with the container name or ID.

<pre>
$ docker logs &lt;container_name_or_id&gt;
</pre>

</details>

<details>
<summary>10. What are the ways to create a Docker image?</summary>

→ **From an existing container**: start with an existing image, customize it with the changes you want, then build a new image from it.

→ **Using a Dockerfile**: use a file of instructions — the Dockerfile — to specify the base image and the changes you want to make to it.

</details>

<details>
<summary>11. What is the basic syntax of a Dockerfile?</summary>

→ **FROM**: It allows you to create the base image.

→ **MAINTAINER**: It is used to specify the name of the developer.

→ **RUN**: A RUN instruction is used to run commands. We can have multiple RUN commands.

→ **CMD**: Used to run a specific command while running the container.

→ **WORKDIR /usr/src/tomcat**: Sets the working directory.

→ **COPY**: It allows you to copy a directory or file from your local system to the Docker container.

→ **ADD**: ADD and COPY do the same, but ADD allows you to add files from a URL.

→ **EXPOSE**: Allows you to listen to a particular port in the container.

</details>

<details>
<summary>12. Write a Dockerfile (for Tomcat).?</summary>

<pre>
FROM ubuntu
RUN apt install JDK -y
RUN mkdir /opt/tomcat
WORKDIR /opt/tomcat
ADD url-to-download-tomcat apache-tomcat.tar.gz
RUN tar -xvf apache-tomcat.tar.gz
RUN mv apache-tomcat /opt/tomcat
EXPOSE 8080
COPY webapps.war /opt/tomcat/webapps
CMD ["catalina.sh", "run"]
</pre>

</details>

<details>
<summary>13. Dockerfile to run a Hello World Java program.?</summary>

<pre>
FROM java:8
COPY HelloWorld.java /HelloWorld.java
RUN javac HelloWorld.java
CMD ["java", "HelloWorld"]
</pre>

</details>

<details>
<summary>14. How do you build Docker images?</summary>

→ Use the `docker build` command with the Dockerfile name and a custom image name/tag.

<pre>
$ docker build -f &lt;dockerfile_name&gt; -t &lt;custom_name:tagname&gt; .
</pre>

</details>

<details>
<summary>15. How can we manage Docker tags?</summary>

→ The tag in Docker is useful to maintain the version of the build before pushing the image to Docker Hub.

<pre>
$ docker tag &lt;custom_image_name&gt; &lt;userName&gt;/&lt;image_name&gt;
</pre>

</details>

<details>
<summary>16. If I don't have an image, how will you pull the Docker image?</summary>

→ Whenever we run the image, Docker first checks the local repository.

→ If the image exists, it runs using that image.

→ If it does not exist, Docker pulls the image from the repository / Docker Hub and then starts running it.

</details>

<details>
<summary>17. What are Docker networks?</summary>

→ Docker allows us to communicate between the containers and from the outer world by using Docker networks.

→ Common network types are bridge, host, overlay, and none.

</details>

---

## Intermediate Level

<details>
<summary>1. Why is a multistage Dockerfile used?</summary>

→ A multistage build allows you to use multiple images to build a final product.

→ In a multistage build, you have a single Dockerfile but can define multiple images inside it to help build the final image.

→ It keeps the final image small because build tools and dependencies are left behind in earlier stages.

<pre>
FROM golang:1.21 AS builder
WORKDIR /app
COPY . .
RUN go build -o myapp

FROM alpine:latest
COPY --from=builder /app/myapp /myapp
CMD ["/myapp"]
</pre>

</details>

<details>
<summary>2. What is a cgroup in Docker?</summary>

→ cgroups provide resource limitation and reporting capability within the container space.

→ They allow granular control over what host resources are allocated to the containers and when they are allocated.

→ They limit CPU, memory, disk I/O, and network usage per container.

</details>

<details>
<summary>3. When you spin up a Docker container it will have an IP — who assigns that?</summary>

→ By default, the container is assigned an IP address for every Docker network it connects to.

→ The IP address is assigned from the pool assigned to the network.

→ The Docker daemon effectively acts as a DHCP server for each container.

</details>

---

*Maintained for interview preparation. Answers are hidden by default — click any question to reveal.*


## Basic Level

<details>
<summary>1. What are layers in a Docker image, and why do they matter?</summary>

→ Explain multi-stage builds and why they’re used.

</details>

<details>
<summary>2. Difference between Docker image and container?</summary>

→ Use a small pinned base image, avoid secrets in build layers, run as non-root, and scan the result. Example: copy only built app files into the runtime stage instead of shipping compilers.

</details>

<details>
<summary>3. What is multi-stage build in Docker?</summary>

→ Build in one stage with compilers and dependencies, then copy only the final binary or assets into a small runtime image. This reduces image size and attack surface. Example: compile a Go binary in golang:builder and copy it into distroless.

</details>


## Intermediate Level

<details>
<summary>1. 🔹 How would you upgrade a PostgreSQL database running inside a Docker container?</summary>

→ I back up the old DB, run a new container with the upgraded PostgreSQL version, restore the data, test it, and then switch over — ensuring minimal downtime.

</details>

<details>
<summary>2. What happens when you run docker run?</summary>

→ Use a small pinned base image, avoid secrets in build layers, run as non-root, and scan the result. Example: copy only built app files into the runtime stage instead of shipping compilers.

</details>

<details>
<summary>3. How does a container differ from a VM under the hood?</summary>

→ Use a small pinned base image, avoid secrets in build layers, run as non-root, and scan the result. Example: copy only built app files into the runtime stage instead of shipping compilers.

</details>

<details>
<summary>4. How do you optimise Dockerfile caching?</summary>

→ Use a small pinned base image, avoid secrets in build layers, run as non-root, and scan the result. Example: copy only built app files into the runtime stage instead of shipping compilers.

</details>

<details>
<summary>5. 3️⃣ What is Docker? Explain its workflow?</summary>

→ Use a small pinned base image, avoid secrets in build layers, run as non-root, and scan the result. Example: copy only built app files into the runtime stage instead of shipping compilers.

</details>

<details>
<summary>6. 2. You rolled out a new sidecar container for caching, and suddenly, Redis connection resets appear intermittently. What’s your hypothesis, and how do you prove or disprove it?</summary>

→ 3. One of your CI runners keeps deleting the /tmp directory during builds, breaking workflows. Walk through your isolation, tracing, and mitigation steps.

</details>

<details>
<summary>7. How would you manage Docker workloads across multiple clouds?</summary>

→ Use a small pinned base image, avoid secrets in build layers, run as non-root, and scan the result. Example: copy only built app files into the runtime stage instead of shipping compilers.

</details>

<details>
<summary>8. How do you manage multi-container dependencies using Docker Compose?</summary>

→ Use a small pinned base image, avoid secrets in build layers, run as non-root, and scan the result. Example: copy only built app files into the runtime stage instead of shipping compilers.

</details>

<details>
<summary>9. 3) Which tools have you used to secure Docker images, and how do you ensure container image security in your CI/CD pipeline?</summary>

→ Use a small pinned base image, avoid secrets in build layers, run as non-root, and scan the result. Example: copy only built app files into the runtime stage instead of shipping compilers.

</details>

<details>
<summary>10. 11) If kubelet stops running, will the containers that were already running continue to run? Why or why not?</summary>

→ Kubernetes controllers compare actual state with the declared spec and create or replace resources to match it. Inspect status, events, and logs to troubleshoot. Example: a Deployment creates a replacement pod when one fails.

</details>

<details>
<summary>11. 1️⃣3️⃣ How do namespaces and cgroups work inside Docker?</summary>

→ Use a small pinned base image, avoid secrets in build layers, run as non-root, and scan the result. Example: copy only built app files into the runtime stage instead of shipping compilers.

</details>

<details>
<summary>12. • What are Docker layers?</summary>

→ Use a small pinned base image, avoid secrets in build layers, run as non-root, and scan the result. Example: copy only built app files into the runtime stage instead of shipping compilers.

</details>

<details>
<summary>13. • How do you reduce Docker image size?</summary>

→ 6️⃣ Kubernetes This is where most interviews go deeper.

</details>

<details>
<summary>14. 2. Can you write a Dockerfile for a Node.js app using multi-stage builds — just something you’d actually use in a real project?</summary>

→ Build in one stage with compilers and dependencies, then copy only the final binary or assets into a small runtime image. This reduces image size and attack surface. Example: compile a Go binary in golang:builder and copy it into distroless.

</details>

<details>
<summary>15. 5. A container has crashed or exited suddenly — how would you go about figuring out what went wrong?</summary>

→ Use a small pinned base image, avoid secrets in build layers, run as non-root, and scan the result. Example: copy only built app files into the runtime stage instead of shipping compilers.

</details>

<details>
<summary>16. 9. In a Dockerfile, what’s the practical difference between using COPY and ADD? When would you prefer one over the other?</summary>

→ COPY copies local build-context files into the image. ADD also supports URL downloads and automatic tar extraction, so use COPY for clarity unless those extra behaviors are needed. Example: COPY app.jar /app/app.jar.

</details>

<details>
<summary>17. 11. Imagine you have a PHP app in a Docker container that needs MySQL credentials — how would you pass those securely?</summary>

→ Use a small pinned base image, avoid secrets in build layers, run as non-root, and scan the result. Example: copy only built app files into the runtime stage instead of shipping compilers.

</details>

<details>
<summary>18. 7. what do you mean by sidecar containers?</summary>

→ Use a small pinned base image, avoid secrets in build layers, run as non-root, and scan the result. Example: copy only built app files into the runtime stage instead of shipping compilers.

</details>

<details>
<summary>19. 8. How do you choose between AKS, App Service, Container Apps and Functions for a modernisation project?</summary>

→ Use a small pinned base image, avoid secrets in build layers, run as non-root, and scan the result. Example: copy only built app files into the runtime stage instead of shipping compilers.

</details>

<details>
<summary>20. 16. How do you pass environment variables during Docker image builds?</summary>

→ Use a small pinned base image, avoid secrets in build layers, run as non-root, and scan the result. Example: copy only built app files into the runtime stage instead of shipping compilers.

</details>

<details>
<summary>21. 17. Which container registry do you use to store Docker images?</summary>

→ 🔀 𝗚𝗶𝘁 &amp; 𝗚𝗶𝘁𝗛𝘂𝗯

</details>

<details>
<summary>22. 21. Which command do you use to access a running ECS container?</summary>

→ Use a small pinned base image, avoid secrets in build layers, run as non-root, and scan the result. Example: copy only built app files into the runtime stage instead of shipping compilers.

</details>


## Advanced Level

<details>
<summary>1. ✅ How would you detect and stop a container escape attempt in a production environment?</summary>

→ ✅ Explain how you would integrate policy enforcement using OPA or Kyverno across clusters.

</details>

<details>
<summary>2. How do you monitor container performance in production?</summary>

→ Wrote a multi-stage Dockerfile during screen sharing.

</details>

<details>
<summary>3. 2️⃣4️⃣ A new Docker image causes production failures. How would you troubleshoot, restore service, and prevent recurrence?</summary>

→ First, I would check container logs and events to identify the issue. If the new image is causing the failure, I would roll back to the previous stable image version to restore service. Then I would investigate the root cause, improve image testing, and add security and vulnerability scans before future deployments. Commands: kubectl logs &lt;pod-name&gt; kubectl describe pod &lt;pod-name&gt; kubectl set image deployment/my-app my-app=myacr.azurecr.io/my-app:v1

</details>

