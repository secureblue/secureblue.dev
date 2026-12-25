---
title: "User namespaces | secureblue"
description: "Brief explanation of unprivileged user namespaces and how the feature is handled in secureblue"
permalink: /articles/userns
---

# User namespaces

[User namespaces](https://en.wikipedia.org/wiki/Linux_namespaces#User_ID_(user)) (userns) are a kernel feature introduced in kernel version 3.8 that can be useful for sandboxing but also exposes a lot of kernel attack surface. When an unprivileged user asks the kernel to create a namespace, the kernel needs to permit that user to do so. Whether this is permitted by the kernel can be controlled via a sysctl flag, or in a more fine-grained way by Linux security modules like SELinux or AppArmor.

There is a [long history](https://madaidans-insecurities.github.io/linux.html#kernel) of vulnerabilities made possible by allowing this functionality for unprivileged users ever since its [introduction](https://gitlab.com/apparmor/apparmor/-/wikis/unprivileged_userns_restriction). The main issue is that user namespaces allow unprivileged users to interact with large areas of kernel code that require elevated [capabilities](https://www.man7.org/linux/man-pages/man7/capabilities.7.html), which would otherwise only be accessible to privileged users.

(Canonical considers user namespaces to be a substantial risk too, and has restricted them via a global AppArmor policy [since 23.10 by opt-in](https://discourse.ubuntu.com/t/spec-unprivileged-user-namespace-restrictions-via-apparmor-in-ubuntu-23-10/37626) and [since 24.04 by default](https://ubuntu.com/blog/whats-new-in-security-for-ubuntu-24-04-lts).)

Given this history and attack surface, you might think we should just disable this functionality altogether. However, if unprivileged user namespaces are disabled globally, then programs like Trivalent and Flatpak can't function.

To mitigate this, we apply a [kernel patch](https://github.com/secureblue/kernel/blob/live/kernel-patches/userns-restricted.patch) that restricts the capabilities granted to unprivileged user namespaces. These restrictions are controlled by the `kernel.secureblue.userns_restricted` sysctl, which is enabled by default in secureblue. With this enabled, if a non-root user creates a user namespace, that namespace can only obtain limited versions of certain capabilities. In particular:

* The `CAP_NET_ADMIN` capability, which normally grants access to a large amount of privileged networking code in the kernel, is limited to a small set of operations on the loopback interface;
* `CAP_NET_RAW` is forbidden;
* Only a short list of filesystem types are allowed to be mounted, even with `CAP_SYS_ADMIN`;
* Kernel modules for additional filesystems are not allowed to be loaded.

These restrictions remove the majority of attack surface associated with unprivileged user namespaces while still allowing the operations needed for Flatpak apps, web browsers like Trivalent, and basic container functionality.
