<p align="center">
  <a href="https://atlas-cmdb.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/atlas-cmdb/.github/main/profile/assets/atlas-mark-dark.svg">
      <img src="https://raw.githubusercontent.com/atlas-cmdb/.github/main/profile/assets/atlas-mark-light.svg" alt="Atlas" width="72">
    </picture>
  </a>
</p>

<h1 align="center">Atlas CMDB</h1>

<p align="center">
  <b>Know what you run, where it runs.</b><br>
  One place for your assets, racks and services, and everything that depends on them.<br>
  <sub>A solution by <a href="https://projectsource.nl">ProjectSource V.o.F.</a></sub>
</p>

<p align="center">
  <a href="https://atlas-cmdb.com"><b>Website</b></a> ·
  <a href="https://registry.atlas-cmdb.com/">Extension registry</a> ·
  <a href="https://registry.atlas-cmdb.com/device-templates/">Device library</a> ·
  <a href="https://github.com/atlas-cmdb/extension-sdk">Build an extension</a>
</p>

---

Atlas is a configuration management database for IT and data centre teams. It replaces scattered
spreadsheets and diagrams with one inventory that shows what depends on what, plans racks with
real hardware, and connects the tools your team already uses, from Zammad tickets to BMC health.

> **Atlas is available soon.** See what it does for your team at **[atlas-cmdb.com](https://atlas-cmdb.com)**.
> Everything around Atlas is open already: build extensions, run the agent and use the device library today.

## What lives here

| Repository | What it is | Licence |
| --- | --- | --- |
| [**extension-sdk**](https://github.com/atlas-cmdb/extension-sdk) | Build, sign and test Atlas extensions in TypeScript: the manifest schema, the `atlas-ext` CLI, the server runtime and the Atlas UI theme | MIT |
| [**extensions**](https://github.com/atlas-cmdb/extensions) | The official extensions: IP address management, Network Scan, Redfish and Zammad | MIT |
| [**agent**](https://github.com/atlas-cmdb/agent) | The Go agent that runs network actions inside your network, under a local policy, over outbound HTTPS only | MIT |
| [**device-templates**](https://github.com/atlas-cmdb/device-templates) | 6,100+ servers, switches, PDUs, racks and modules with dimensions, power, ports and faceplate photos | CC0 data, MIT code |
| [**registry**](https://github.com/atlas-cmdb/registry) | The signed index Atlas installs extensions from, served at [registry.atlas-cmdb.com](https://registry.atlas-cmdb.com/index.json) | |
| [**atlas-cmdb.github.io**](https://github.com/atlas-cmdb/atlas-cmdb.github.io) | The website, [atlas-cmdb.com](https://atlas-cmdb.com) | |

## Build an extension

An extension is one signed package: custom elements that Atlas mounts into its pages, widgets and
asset tabs, plus an optional server part that runs in its own locked-down container. It never
touches the database: it calls the Atlas API with a short-lived token, limited to the scopes an
administrator approved.

[![npm](https://img.shields.io/npm/v/@atlas-cmdb/extension-sdk?label=%40atlas-cmdb%2Fextension-sdk)](https://www.npmjs.com/package/@atlas-cmdb/extension-sdk)
[![npm](https://img.shields.io/npm/v/@atlas-cmdb/ui?label=%40atlas-cmdb%2Fui)](https://www.npmjs.com/package/@atlas-cmdb/ui)

```sh
npm i -D @atlas-cmdb/extension-sdk @atlas-cmdb/ui vite svelte @sveltejs/vite-plugin-svelte
npx atlas-ext keygen acme --out ~/.atlas-keys            # once per publisher
npx atlas-ext validate
npx atlas-ext build --key ~/.atlas-keys/acme.key         # → dist/<id>-<version>.atlasx
```

Start with the [SDK quick start](https://github.com/atlas-cmdb/extension-sdk#quick-start), and see the
[official extensions](https://github.com/atlas-cmdb/extensions) for complete examples.
To list your extension in the official registry, add your repository and publisher key by pull request
([how publishing works](https://github.com/atlas-cmdb/registry#publishing-a-version)).

## Reach your network with the agent

Network scans and BMC readings run on a small agent next to your devices. Atlas never connects
into your network: the agent claims jobs over outbound HTTPS, runs only its fixed catalog of eight
typed actions (ping, TCP probe, ARP, DNS, SNMP, HTTP and Redfish) and only against the networks your
local policy allows.

```sh
atlas-agent register --url https://atlas.example.com --token atlasr_…
atlas-agent policy check
atlas-agent run
```

Binaries are on the [releases page](https://github.com/atlas-cmdb/agent/releases) and the image is
`ghcr.io/atlas-cmdb/agent`.

## Use the device library

The library is published as static JSON and images with CORS enabled, so any DCIM tool can use it:

```ts
const base = 'https://registry.atlas-cmdb.com/device-templates/';
const manifest = await fetch(base + 'manifest.json').then((r) => r.json());
const hit = manifest.devices.find((d) => d.search.includes('r650'));
const device = await fetch(base + hit.path).then((r) => r.json()); // u_height, power, ports, image_urls
```

Have hardware that is missing? [Add a device](https://github.com/atlas-cmdb/device-templates/issues/new?template=1-new-device.yml)
or [add photos](https://github.com/atlas-cmdb/device-templates/issues/new?template=2-add-photos.yml) through a form, no git needed.

## How trust works

- Every extension is signed twice: by its publisher and, through the index, by the registry.
- Atlas pins the registry key in its code and never trusts a key it downloads.
- An expired or older index is refused, so a compromised website can delay updates but cannot ship code.
- Extensions run in their own containers, without database access, and reach only the hosts their settings allow.
