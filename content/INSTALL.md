---
title: "Install | secureblue"
description: "Steps to install secureblue"
permalink: /install
---

# Install

## [Table of Contents](#table-of-contents)
{: #table-of-contents}

- [Pre-install](#pre-install)
- [License](#license)
- [Installation](#installation)
  - [Secureblue ISO (Desktop)](#iso)
    - [ISO Verification](#verification)
  - [Ignition (Server)](#ignition)
  - [Rebase (IoT)](#rebase)
  - [Rebase (ARM64 - Beta)](#arm64)
  - [Importing SecureBoot key](#key)
- [Post-install](#post-install)

<hr>

## [Pre-install](#pre-install)
{: #pre-install}

{% include alert.html type='note' content='The cross-platform Fedora Media Writer is the <em>official, tested, and supported</em> method for the creation of bootable media. Instructions are available in the <a href="https://docs.fedoraproject.org/en-US/fedora-user-docs/preparing-boot-media/">Fedora documentation</a>. Do <a href="https://github.com/ventoy/Ventoy/issues/2795">not</a> use Ventoy.' %}

Before installation, the following checks are recommended:

- Ensure SecureBoot is enabled.
- Ensure your BIOS is up-to-date by checking its manufacturer's website.
- Set a BIOS password to prevent tampering.

<hr>

## [License](#license)
{: #license}

secureblue includes a combination of software packages, each under its own licensing terms. The license of secureblue is the [Apache License 2.0](http://www.apache.org/licenses/LICENSE-2.0). The license of secureblue does not supersede the licenses of upstream code and content contained in secureblue images.

```
Copyright 2024-2026 The Secureblue Authors

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this software except in compliance with the License.
You may obtain a copy of the License at

http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
```

<hr>

## [Installation](#installation)
{: #installation}

To install secureblue, you will use one of the following processes. Consult the table below for the right starting point for your use case. For more details on the available images, have a look at the <a href="/images">list of available images</a> before proceeding.

| Image Type | Installation Process                                                                           | Recommended Use Cases          |
|------------|------------------------------------------------------------------------------------------------|--------------------------------|
| Desktop    | Direct installation with a [secureblue ISO](#iso)                                              | Desktop/laptop end user        |
| CoreOS     | Installation using [Ignition via Butane](#ignition).                                           | Cloud, containerized workloads |
| IoT        | Installation via [rebase](#rebase).                                                            | Edge computing, bare-metal     |

Things to remember during installation:

- Select the option to encrypt the drive you're installing to.
- Use a [strong password](https://www.eff.org/dice) when prompted.
- Select wheel group membership for your user when prompted.

### [Secureblue ISO (Desktop)](#iso)
{: #iso}

{% include alert.html type='note' content='<code>nvidia-open</code> images are recommended for systems with NVIDIA GPUs Turing or newer (GTX 16XX+, RTX 20XX+). These include NVIDIA&#39;s proprietary drivers with their new <a href="https://github.com/NVIDIA/open-gpu-kernel-modules">open source kernel modules</a>, not to be confused with the reverse engineered open source Nouveau drivers (available in the <code>main</code> images). <code>nvidia</code> images are recommended for systems with NVIDIA GPUs Pascal or older. These include the closed source kernel modules from NVIDIA. Consult <a href="https://nouveau.freedesktop.org/CodeNames.html">this page</a> if you&#39;re not sure what family your GPU belongs to.' %}

<form method="GET">
  <div class="select-group">
    <div>
      <label for="de"><i>Desktop Environment:</i></label><br>
      <select name="de" id="de" required>
        <option value="" disabled selected hidden>Select an environment</option>
        <option value="silverblue">GNOME</option>
        <option value="kinoite">KDE Plasma</option>
        <option value="sericea">Sway</option>
      </select>
    </div>
    <div>
      <label for="nvidia"><i>NVIDIA Proprietary Drivers:</i></label><br>
      <select name="nvidia" id="nvidia" required>
        <option value="" disabled selected hidden>Do you have NVIDIA?</option>
        <option value="main">No</option>
        <option value="nvidia">Yes, closed kernel modules (pre-Turing)</option>
        <option value="nvidia-open">Yes, open kernel modules (Turing and later)</option>
      </select>
    </div>
  </div>
  <br>
  <i>Download options</i><br />
  <button type="submit" formaction="https://isos.secureblue.dev/download">Download ISO</button>
  <button type="submit" formaction="https://isos.secureblue.dev/downloadTorrent" formtarget="_blank" >Download torrent</button>
  <br /><br />
  <i>Verification files</i><br />
  <button type="submit" formaction="https://isos.secureblue.dev/downloadSHA256SUM">Download ISO checksum</button>
  <button type="submit" formaction="https://isos.secureblue.dev/downloadTorrentSHA256SUM">Download torrent checksum</button>
  <a href="https://isos.secureblue.dev/secureblue-keyring.gpg" class="button">Download&nbsp;keyring</a>
  <br /><br />
</form>

#### [ISO Verification](#verification)
{: #verification}

Verify the secureblue installation media before proceeding: <a href="/verification" target="_blank" class="button">Verification</a>

### [Ignition (CoreOS)](#ignition)
{: #ignition}

Follow the [Fedora CoreOS docs](https://docs.fedoraproject.org/en-US/fedora-coreos/getting-started/), [Ignition docs](https://docs.fedoraproject.org/en-US/fedora-coreos/producing-ign/), and [Butane docs](https://coreos.github.io/butane/) to configure initialization for your CoreOS instance(s).

You can use our [example.butane](https://github.com/secureblue/secureblue/blob/live/docs/example.butane) as a starting point.

### [Rebase (IoT)](#rebase)
{: #rebase}

Install Fedora IoT using one of the [official methods](https://fedoraproject.org/iot/download).

Before rebasing to secureblue IoT, you need to temporarily disable SecureBoot. Otherwise, if you do not want or cannot disable SecureBoot, you need to follow [these steps](#key).

Once you are ready, rebase to secureblue IoT by selecting an appropriate image from [this list](https://secureblue.dev/images#iot), and then running the following commands as root. Open a root shell:

```
sudo -i
```

Then run:

```
mkdir -p /etc/pki/containers /etc/containers/registries.d
echo '-----BEGIN PUBLIC KEY-----
MFkwEwYHKoZIzj0CAQYIKoZIzj0DAQcDQgAEdruKsOhUkgdd0lNDHNBymE2Wyb/p
GVnx59QbNoGFbImqZLRVt6uQnO9MfiHU9IZiJl9aNetfAqDsgsltAUQnXQ==
-----END PUBLIC KEY-----' > /etc/pki/containers/secureblue-2025.pub
echo '{
  "default": [{"type": "reject"}],
  "transports": {
    "docker": {
      "ghcr.io/secureblue": [
        {
          "type": "sigstoreSigned",
          "keyPath": "/etc/pki/containers/secureblue-2025.pub",
          "signedIdentity": {"type": "matchRepository"}
        }
      ]
    }
  }
}' > /etc/containers/policy.json
echo 'docker:
  ghcr.io/secureblue:
    use-sigstore-attachments: true' > /etc/containers/registries.d/secureblue.yaml
bootc switch --enforce-container-sigpolicy ghcr.io/secureblue/${IMAGE_NAME}:latest
rm /etc/containers/policy.json /etc/pki/containers/secureblue-2025.pub /etc/containers/registries.d/secureblue.yaml
exit
```

### [Rebase (ARM64 - Beta)](#arm64)
{: #arm64}

Some of our images have Beta support for the ARM64 / aarch64 architecture. Consult the <a href="/images">list of available images</a> to check which images have aarch64 support. For images with aarch64 support, our image manifests are multiarch. This means that to install a secureblue aarch64 image, simply install Fedora Atomic using a Fedora Atomic ISO, and then rebase using `bootc` as root. Open a root shell:

```
sudo -i
```

Then run:

```
mkdir -p /etc/pki/containers /etc/containers/registries.d
echo '-----BEGIN PUBLIC KEY-----
MFkwEwYHKoZIzj0CAQYIKoZIzj0DAQcDQgAEdruKsOhUkgdd0lNDHNBymE2Wyb/p
GVnx59QbNoGFbImqZLRVt6uQnO9MfiHU9IZiJl9aNetfAqDsgsltAUQnXQ==
-----END PUBLIC KEY-----' > /etc/pki/containers/secureblue-2025.pub
echo '{
  "default": [{"type": "reject"}],
  "transports": {
    "docker": {
      "ghcr.io/secureblue": [
        {
          "type": "sigstoreSigned",
          "keyPath": "/etc/pki/containers/secureblue-2025.pub",
          "signedIdentity": {"type": "matchRepository"}
        }
      ]
    }
  }
}' > /etc/containers/policy.json
echo 'docker:
  ghcr.io/secureblue:
    use-sigstore-attachments: true' > /etc/containers/registries.d/secureblue.yaml
bootc switch --enforce-container-sigpolicy ghcr.io/secureblue/${IMAGE_NAME}:latest
rm /etc/containers/policy.json /etc/pki/containers/secureblue-2025.pub /etc/containers/registries.d/secureblue.yaml
exit
```

### [Importing SecureBoot key](#key)
{: #key}

You only need to follow these steps if you are rebasing from a non-secureblue image and do not want to or cannot disable SecureBoot. If you are a CoreOS user, you can skip these steps if using our example Butane file.

Download the secureblue key:

```
curl -O https://raw.githubusercontent.com/secureblue/secureblue/refs/heads/live/files/system/usr/share/pki/akmods/certs/akmods-secureblue.der
```

Verify the integrity of the downloaded key:

```
sha256sum akmods-secureblue.der
```

Which should give the following output:

```
fb8491059eabecf332f6a9e01e3aa35f0832f2f4d43df3f6f5ce2dfdac0ba9a8  akmods-secureblue.der
```

If your output does not match the expected result, please report it to on the [official Discord server](https://github.com/secureblue/secureblue) or [GitHub repo](https://github.com/secureblue/secureblue/issues).

For convenience, disable the timeout in the mokutil UEFI menu UI:

```
sudo mokutil --timeout -1
```

Finally, import the secureblue key:

{% include alert.html type='note' content='The next command will prompt for a MOK password. Input "secureblue".' %}

```
sudo mokutil --import akmods-secureblue.der
```

At next reboot, the mokutil UEFI menu UI will be displayed (*QWERTY* keyboard input and navigation).
Then, select "Enroll MOK", and input "secureblue" as the password.

<hr>

## [Post-install](#post-install)
{: #post-install}

Finish setting up your secureblue installation: <a href="/post-install" target="_blank" class="button">Post-install steps</a>
