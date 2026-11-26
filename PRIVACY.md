# WikiDocs on TOS privacy policy

The NAS administrator operates this private instance. WikiDocs stores account profiles, password hashes, session material, Markdown documents, attachments and version history on the NAS. Logs can include network addresses and operational details. Administrators control who can read or change the wiki.

The upstream release-check service at `pulse.wikidocs.app` receives the installed version and runtime mode at startup and periodically thereafter. Its operator also sees the connection metadata needed to serve the request. Installation and updates contact package and image distribution services. A user's browser can contact external content hosts when a wiki page embeds externally hosted media.

Wiki data remain until edited, deleted or cleaned under the instance's retention settings. Revisions and backups can contain older copies. Contact the NAS administrator for access, correction or deletion, and protect backups and signing material. Use TLS for access from outside a trusted network.

Use this repository for package support and omit private content and credentials.
