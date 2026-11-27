<p align="center">
  <a href="https://doc.style">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/DocStyleOrg/.github/main/logo.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/DocStyleOrg/.github/main/logo-light.svg">
      <img src="https://raw.githubusercontent.com/DocStyleOrg/.github/main/logo-light.svg" alt="DocStyle" width="320">
    </picture>
  </a>
</p>

**DocStyle** is a workspace for notes, wiki pages, issues and checklists, shipped as a single Rust binary with a web UI and a terminal UI that aims for feature parity with it.

DocStyle is built around local-first collaboration:

- **Every page is a CRDT document** of structured rich text, built on [Loro](https://loro.dev).
- **Every device is a replica** that works offline and syncs when it reconnects.
- **People edit together in real time**, in the browser or in the terminal.
- **Self-hosted, no identity provider required:** passwords and one-time sign-in links work out of the box, and
  OIDC (such as Microsoft Entra ID) is optional.

## Repositories

| Repository | What |
|---|---|
| [DocStyle](https://github.com/DocStyleOrg/DocStyle) | The app: server, sync engine, web UI and TUI |
| [loro-prosemirror](https://github.com/DocStyleOrg/loro-prosemirror) | DocStyle's fork of the Loro–ProseMirror binding |

Learn more at **[doc.style](https://doc.style)**.
