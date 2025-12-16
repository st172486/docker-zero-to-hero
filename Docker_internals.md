import pypandoc

md_content = """
# 🐳 Containers Are Just Processes – Deep OS-Level Explanation

This document explains **what it truly means that containers are just processes**, what the **kernel really does**, what **libraries (libs)** are inside containers, and how this all connects to **Docker, VMs, Kubernetes, and system performance**.

---

## ✅ 1. What Does “Containers Are Just Processes on the Host” Really Mean?

A container is just a **normal Linux process** with isolation provided by the kernel.

Technically:

Container = Linux Process + Namespaces + cgroups

Running:
docker run nginx

Means:
✅ Starting a Linux process  
❌ Not starting a new OS  
❌ Not starting a new kernel  

---

## ✅ 2. What Is the Kernel?

The kernel is the **core of the OS** that controls:
- CPU scheduling
- Memory management
- Disk access
- Networking
- Security

All containers **share the same kernel**.

---

## ✅ 3. VM vs Container at Kernel Level

### Virtual Machine:
Your App → Guest Kernel → Hypervisor → Host Kernel → Hardware

### Container:
Your App → Host Kernel → Hardware

---

## ✅ 4. What Are Libraries (Libs)?

Libraries are **runtime dependency files**, such as:
- .NET runtime DLLs
- OpenSSL
- glibc
- zlib

These are included in the image, but the kernel is NOT.

---

## ✅ 5. What’s Inside a Docker Image?

- Your App
- Language Runtime
- Linux system libs
- Config files

❌ No kernel inside images.

---

## ✅ 6. Memory Comparison

VMs duplicate kernels → High memory usage  
Containers share one kernel → Low memory usage  

---

## ✅ 7. Why Containers Feel Like Mini OS

They use:
- Namespaces for isolation
- cgroups for resource limits

But system calls still go to the **host kernel**.

---

## ✅ 8. Why Windows Uses Linux VM for Docker

Because containers require Linux kernel features.

---

## ✅ 9. Interview One-Line Summary

A container is a Linux process isolated by namespaces and cgroups that shares the host OS kernel.

---

✅ Author: Suraj Tripathi  
✅ Topic: Docker Core OS Internals
"""
