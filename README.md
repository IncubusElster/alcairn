# Alcairn

[Русский](README.ru.md)

Alcairn defines the shared Alpine/OpenRC userspace for OSTree deployments. The [Atomic base profile](profiles/atomic-base.json) lists the Alpine series, APK world roots and OpenRC services. The device repository supplies its kernel, firmware, boot layout, release keys and desktop.

Install the bootstrap roots into a fresh target with `apk add --initdb` before installing the system and deployment roots. Use the matching Alpine main/community and signed Alcairn APK repositories. The image consumer resolves exact project package versions from its pinned APK catalog. Enable the listed runlevel links inside the target. Optional services apply when their init scripts are installed. The base profile describes userspace; boot and recovery require a device profile.

The deployment tools are apk-ostree and its OCI helper. The Cardputer image is assembled in Alcard. A consumer pins an Alcairn commit and exports the profile from that commit for offline builds.

## Deployment configuration

`alcairn-atomic-init` supplies the mkinitfs policy at `/usr/lib/apk-ostree/initramfs-init.patch`. Both image construction and regeneration apply it to Alpine's installed init. A new stateroot uses OSTree's writable deployment `/etc`. The Cardputer factory pair explicitly uses a shared overlay because Hello configures its account after both deployments exist. Existing cards keep their overlay when installing a new client.

To migrate one configured deployment, shut the card down and mount its physical root on a separate Linux system. Use an offline backup, the full checksum and the serial printed by `ostree admin --sysroot=/mnt/card status --json`. The destination must contain this initramfs policy. As root, run `python3 initramfs/migrate-etc /mnt/card alcard CHECKSUM.SERIAL` from the matching Alcairn checkout. The host needs OSTree, rsync with ACL and xattr support, and Linux OverlayFS. The tool copies the merged view before changing the destination. After synchronizing it sets a marker in the deployment's writable `/etc`. Interrupted runs can be retried. The previous deployment continues using the original upper directory. Boot both entries and verify the account, file deletions, permissions and shared home before retiring any recovery media.

Original work is licensed under [GPL-3.0-or-later](LICENSE).
