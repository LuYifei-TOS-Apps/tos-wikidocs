# WikiDocs for TOS 7

WikiDocs hosts a private, file-based Markdown wiki. This package uses the upstream WikiDocs 2.0.6 image on x86_64 and aarch64.

Open WikiDocs from App Center or visit `http://NAS:19158` on a trusted LAN. Enter a site title and create the first administrator. Set up the administrator before giving other people access to the port. Create a page and save your first document. Use an authenticated TLS proxy for remote access.

WikiDocs runs as UID and GID 1000. The initializer generates a local signing secret and creates the dataset directory. In Docker Manager, find the data mounted at `/var/lib/wikidocs`. Stop the app before backing up this directory, including its protected signing material. Check uninstall options and backup status when replacing the package.

[Privacy policy](PRIVACY.md) · [Upstream documentation and license](https://github.com/Zavy86/WikiDocs)
