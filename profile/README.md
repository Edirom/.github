# Welcome to [Virtueller Forschungsverbund Edirom (ViFE)](https://www.edirom.de/)

This github organization hosts repositories of several ViFE projects. Click a project to see its repositories. Archived repositories are not listed.

<details>
<summary><b>Edirom Online</b> – tool for presenting historical-critical music editions in digital form</summary>

A running [Edirom Online](https://edirom.github.io/Edirom-Online/) consists of the **frontend**, the **backend** and one or more **edition packages** (XAR) with the edition data.

| Core repository | Role |
|---|---|
| [Edirom-Online](https://github.com/Edirom/Edirom-Online) | start here: documentation, Docker setup that combines frontend, backend and an edition, releases, issues that concern the whole application |
| [Edirom-Online-Frontend](https://github.com/Edirom/Edirom-Online-Frontend) | user interface (JavaScript, served by nginx) |
| [Edirom-Online-Backend](https://github.com/Edirom/Edirom-Online-Backend) | reads the edition data and delivers it to the frontend (XQuery, runs in eXist-db) |
| [Edirom-Online-API](https://github.com/Edirom/Edirom-Online-API) | OpenAPI definition of the backend |
| [EditionExample](https://github.com/Edirom/EditionExample) | example edition: shows how edition data are structured, test data for Edirom Online, starting point for new editions |
| [edirom-edition-schema](https://github.com/Edirom/edirom-edition-schema) | schemas for the Edirom-specific files of an edition (edition file, preferences) that the backend reads; music and text data follow the MEI and TEI schemas |

<dl><dd>

<details>
<summary>Web components – replace the parts of the frontend step by step</summary>

The components can also be reused in other applications. Demos: [edirom-web-components](https://github.com/Edirom/edirom-web-components) ([live](https://edirom.github.io/edirom-web-components/))

- desktop and windows: [edirom-desktop](https://github.com/Edirom/edirom-desktop), [edirom-window](https://github.com/Edirom/edirom-window), [edirom-controls](https://github.com/Edirom/edirom-controls), [edirom-core-web-components](https://github.com/Edirom/edirom-core-web-components)
- navigation: [edirom-navigator](https://github.com/Edirom/edirom-navigator), [edirom-concordance-navigator](https://github.com/Edirom/edirom-concordance-navigator)
- views: [edirom-image-viewer](https://github.com/Edirom/edirom-image-viewer), [edirom-verovio-renderer](https://github.com/Edirom/edirom-verovio-renderer), [edirom-text-viewer](https://github.com/Edirom/edirom-text-viewer), [edirom-annotation-view](https://github.com/Edirom/edirom-annotation-view), [edirom-audio-player](https://github.com/Edirom/edirom-audio-player), [edirom-video-player](https://github.com/Edirom/edirom-video-player), [edirom-3d-viewer](https://github.com/Edirom/edirom-3d-viewer)
- devices and login: [edirom-connected-workspace](https://github.com/Edirom/edirom-connected-workspace), [edirom-qr-code-scanner](https://github.com/Edirom/edirom-qr-code-scanner), [edirom-authentication](https://github.com/Edirom/edirom-authentication), [edirom-keycloak-handler](https://github.com/Edirom/edirom-keycloak-handler)

</details>

<details>
<summary>More software and tools for creating editions</summary>

- [edirom-mobile](https://github.com/Edirom/edirom-mobile) – interface for smartphones and tablets
- [edirom-ws-server](https://github.com/Edirom/edirom-ws-server) – WebSocket relay for the Connected Workspace
- [Edirom-Edition-Packaging](https://github.com/Edirom/Edirom-Edition-Packaging), [edirom-edition-template](https://github.com/Edirom/edirom-edition-template) – Ant build for packaging edition data as XAR, template for an edition data repository
- tools: [sourceImageCartographer](https://github.com/Edirom/sourceImageCartographer), [sourceManager](https://github.com/Edirom/sourceManager), [edirom-oXygen-framework](https://github.com/Edirom/edirom-oXygen-framework), [edirom-online-scripts-and-queries](https://github.com/Edirom/edirom-online-scripts-and-queries)

</details>

</dd></dl>

</details>

<br>

<details>
<summary><b>Carl-Maria-von-Weber-Gesamtausgabe (WeGA)</b></summary>

- [WeGA-WebApp](https://github.com/Edirom/WeGA-WebApp), [WeGA-WebApp-lib](https://github.com/Edirom/WeGA-WebApp-lib), [WeGA-WebApp-Mirador](https://github.com/Edirom/WeGA-WebApp-Mirador)
- [WeGA-ODD](https://github.com/Edirom/WeGA-ODD)

</details>

<br>

<details>
<summary><b>Tools</b></summary>

- [Cartographer-App](https://github.com/Edirom/Cartographer-App) – capturing the position of zones on facsimile images
- [CollAna](https://github.com/Edirom/CollAna) – collation of music prints
- [SMuFL-Browser](https://github.com/Edirom/SMuFL-Browser)
- [odd-api](https://github.com/Edirom/odd-api)

</details>

<br>

<details>
<summary><b>Bargheer Fiedellieder</b> – digital edition</summary>

- [Bargheer-Edition](https://github.com/Edirom/Bargheer-Edition), [Bargheer-EdiromOnline](https://github.com/Edirom/Bargheer-EdiromOnline)

</details>

<br>

<details>
<summary><b>MEI Garage / TEI Garage</b> – conversion and validation of encodings</summary>

- [MEIGarage](https://github.com/Edirom/MEIGarage)
- web clients: [garage-webclient](https://github.com/Edirom/garage-webclient), [vife-meigarage-webclient](https://github.com/Edirom/vife-meigarage-webclient)
- plugins: [mei-validator](https://github.com/Edirom/mei-validator), [mei-xsl-converter](https://github.com/Edirom/mei-xsl-converter), [mei-customization](https://github.com/Edirom/mei-customization), [meico-converter](https://github.com/Edirom/meico-converter), [verovio-converter](https://github.com/Edirom/verovio-converter), [lilypond-converter](https://github.com/Edirom/lilypond-converter)

</details>

<br>

<details>
<summary><b>MerMEId</b> – metadata editor for MEI</summary>

- [MerMEId](https://github.com/Edirom/MerMEId)

</details>

<br>

<details>
<summary><b>Edirom Summer School</b> – website and course material</summary>

- [ess-website](https://github.com/Edirom/ess-website)
- [Edirom-Online-Course](https://github.com/Edirom/Edirom-Online-Course) – example edition used for teaching Edirom Online at the Summer School

</details>

<br>

<details>
<summary><b>ViFE</b> – website and infrastructure</summary>

- [ViFE-website](https://github.com/Edirom/ViFE-website), [Jenkins](https://github.com/Edirom/Jenkins)

</details>

## ViFE projects with their own organization

[Beethovens Werkstatt](https://github.com/BeethovensWerkstatt) · [Detmolder Hoftheater](https://github.com/Detmolder-Hoftheater) · [Freischütz Digital](https://github.com/Freischuetz-Digital) · [Gumpenhuber](https://git.uni-paderborn.de/vife/gumpenhuber) (GitLab) · [Henze-Digital](https://github.com/Henze-Digital)
