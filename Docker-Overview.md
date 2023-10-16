# Overview
Docker is an open platform for developing, shipping and running applications and it separates the applications from 
infrastructure. In Docker, an application runs on a docker container. Each container is like a separate device from 
some point of view. Because, each container has its own computing power, storage and network. If multiple containers 
want to communicate with others, they need a network bridge.

Unlike virtual machines, containers do not have high overhead and hence enable more efficient usage of the underlying 
system and resources.

![alt text](./containers_vs_VM.png)

From the architecture of the Virtual machine it seems that there is an extra layer of the host OS known as Hypervisor. 
Each VM is running on the Hypervisor and each VM has own OS. That is why VM is taking extra resources form the physical 
layer, and it is much slower than the Docker system.(
**Hypervisor:**
A hypervisor in the context of virtualization and virtual machines (VMs) is a software or hardware layer that enables
multiple virtual machines to run on a single physical host system. It provides the abstraction and control necessary
to manage and allocate the physical resources (CPU, memory, storage, and network) among the virtual machines.)

On the other hand the containers are running on the Docker Engine/Demon.
Docker containers do not contain a full operating system like traditional virtual machines (VMs) do. Instead, they share
the host operating system's kernel and only include the necessary components to run a specific application or service. 
This approach is what makes Docker containers lightweight and efficient.

### How The Docker creates containers without including the full Operating system?

Docker containers are lightweight because they leverage the host operating system's kernel and share resources 
efficiently using namespaces and cgroups. They only include the application code, dependencies, and runtime libraries 
needed to run the specific application, making them much smaller and faster to create than traditional VMs, which 
include a full operating system. This approach makes Docker containers an ideal choice for deploying and scaling 
applications in a highly efficient manner. 

The Docker following many approach to create containers.

* **Shared Kernel:** 
  Containers use a shared kernel with the host operating system. This means that they don't have 
  their own separate kernel. The host operating system's kernel is responsible for managing system resources and 
  providing low-level services like process management, file system access, and network communication.

* **Namespace Isolation:**
  Docker leverages Linux namespaces to provide isolation for various system resources, such as process IDs, 
  file systems, network interfaces, and more. Each container gets its own isolated namespace for these resources, 
  which creates the illusion of having its own environment. These namespaces ensure that processes running inside a 
  container can't interfere with processes outside the container.

* **Cgroups (Control Groups):** 
  Docker uses cgroups to control and limit the resource usage of containers, including CPU, memory, and I/O. Cgroups 
  allow Docker to allocate and control resources for containers without requiring a separate operating system for each.

* **Container Image:**
  Docker containers are built from container images. These images are essentially a lightweight package that includes
  the application code, its dependencies, and any necessary runtime libraries. The image doesn't include a 
  full operating system; instead, it relies on the host's kernel and system libraries.

* **Layered File System:** 
  Docker uses a layered file system to efficiently manage image components. Each layer represents changes to the file 
  system, and multiple containers can share common layers. This reduces the storage footprint and speeds up image and 
  container creation.

* **Container Runtimes:** 
  Docker relies on container runtimes like containerd or runc to create and manage containers. These runtimes interact 
  with the host's kernel and apply the isolation, resource controls, and filesystem layers to run the container.


## Docker Client

## Docker Server

## Docker Architecture

![alt text](https://docs.docker.com/get-started/images/docker-architecture.png)

## Docker Image

## Container

## Docker Engine

## Docker File

## Docker Compose

## Docker Network