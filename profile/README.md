<p align="center">
  <img src="logo.svg" alt="" width="96" height="96">
</p>

<h1 align="center">Dockpost</h1>

<p align="center"><b>The mail client you can take apart.</b></p>

<p align="center">
  An open-source mail client for Windows, macOS and Linux with a deliberately small core.<br>
  Everything you see, the mail view included, is an add-on you can disable, remove or replace.
</p>

<p align="center">
  <a href="https://github.com/dockpost/dockpost/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/dockpost/dockpost?label=download&color=3555E0"></a>
  <a href="https://dockpost.org"><img alt="Website" src="https://img.shields.io/badge/web-dockpost.org-3555E0"></a>
  <a href="https://www.npmjs.com/package/@dockpost/sdk"><img alt="SDK on npm" src="https://img.shields.io/npm/v/@dockpost/sdk?label=%40dockpost%2Fsdk&color=3555E0"></a>
  <a href="https://github.com/dockpost/dockpost/blob/main/LICENSE"><img alt="Licence: MPL-2.0" src="https://img.shields.io/badge/licence-MPL--2.0-3555E0"></a>
</p>

<p align="center">
  <img src="mail.png" alt="Dockpost's mail view: folders, and an inbox with six messages" width="600">
</p>

## What's in here

| Repository | What it is |
| --- | --- |
| [**dockpost**](https://github.com/dockpost/dockpost) | The app: a small Rust core, the add-on host, the SDK and the add-on registry. Start here. |
| [dockmail](https://github.com/dockpost/dockmail) | Mail view: read, write, archive and undo. |
| [dockcalendar](https://github.com/dockpost/dockcalendar) | Calendar view: a week of your calendars. |
| [docktasks](https://github.com/dockpost/docktasks) | Tasks view: task lists that sync with the server. |
| [dockjmap](https://github.com/dockpost/dockjmap) | Provider for JMAP servers such as Stalwart: mail, calendars and tasks. |
| [dockoutlook](https://github.com/dockpost/dockoutlook) | Provider for Outlook.com accounts, through Microsoft Graph. |
| [dockpost-site](https://github.com/dockpost/dockpost-site) | The [dockpost.org](https://dockpost.org) website. |

## Add-ons all the way down

- **Views** are web pages in a sandbox. They reach your data only through the permissions they ask for.
- **Providers** that talk to mail servers are WebAssembly components with fixed limits.
- **Every add-on is signed** by its author, and the app checks the signature before it installs one.

## Build your own

Write a view in Svelte (or any web stack) against [`@dockpost/sdk`](https://www.npmjs.com/package/@dockpost/sdk), or a provider in Rust.
The [add-on guide](https://github.com/dockpost/dockpost/blob/main/docs/addons/README.md) takes you from an empty folder to an add-on in the app.

## Get involved

Bugs and ideas go to [dockpost/dockpost issues](https://github.com/dockpost/dockpost/issues). Pull requests are welcome in every repository here.
