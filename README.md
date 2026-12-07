# Alcairn

[Русский](README.ru.md)

Alcairn defines the shared Alpine/OpenRC userspace for OSTree deployments. The [Atomic base profile](profiles/atomic-base.json) lists the Alpine series, APK world roots and OpenRC services. The device repository supplies its kernel, firmware, boot layout, release keys and desktop.

Install the bootstrap roots into a fresh target with `apk add --initdb` before installing the system and deployment roots. Use the matching Alpine main/community and signed Alcairn APK repositories. The image consumer resolves exact project package versions from its pinned APK catalog. Enable the listed runlevel links inside the target. Optional services apply when their init scripts are installed. The base profile describes userspace; boot and recovery require a device profile.

The deployment tools are apk-ostree and its OCI helper. The Cardputer image is assembled in Alcard. A consumer pins an Alcairn commit and exports the profile from that commit for offline builds.

Original work is licensed under [GPL-3.0-or-later](LICENSE).
