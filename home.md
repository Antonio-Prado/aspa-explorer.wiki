![ASPA Explorer](uploads/e607b72f77db416f7821d2b75f00f315/logo.svg){height=80}

# ASPA Explorer

Browse the validated **ASPA** (Autonomous System Provider Authorization) objects of the RPKI in the browser, as seen by a [Routinator](https://github.com/NLnetLabs/routinator) validator.

**Live site:** <https://aspa.ping6.it/> · **In-app guide:** <https://aspa.ping6.it/guide.html> · **Validator:** <https://rpki.ping6.it/>

![Looking up AS680, with its history and the AS path check below](uploads/dd1361b424def725c7e357d0869e017d/lookup-light.jpg)

## In this wiki

| Page | What it covers |
|---|---|
| [User guide](User-guide) | How the interface works, how to [check an AS path](User-guide#checking-an-as-path), what each number means, where the data comes from |
| [Accessibility](Accessibility) | What is in place, known limitations, how to report a barrier |
| [Deployment](Deployment) | How to run your own instance |

## At a glance

- Look up any AS: its own ASPA and every ASPA that names it as a provider.
- Check an AS path against the ASPA verification procedure, hop by hop, with the reason for a Valid, Unknown or Invalid verdict.
- Check the routes that the RIPE RIS collectors see for a prefix or an AS: how many are valid, unknown or invalid, and the paths with a valley.
- Overview tiles (with the coverage of the ASes seen in BGP) and charts, among them the adoption of ASPA over time, with download of the daily data.
- Recent changes, an Atom feed of them and the history of one AS.
- ASPA quality: checks that point at likely mistakes in the ASPAs (contradictions, private AS numbers, mutual providers, providers no collector sees, expiring objects), and the neighbours of an origin compared with its ASPA.
- A filterable table of all ASPAs.
- English interface and guide, light and dark themes, keyboard operable.
- A static page: no build step, no dependencies, no cookies.

![Overview in the dark theme](uploads/758c3d51537dd49872fbaf3bff1a27ee/overview-dark.jpg)

![Checking the AS path 3356 1299 680 against the ASPA verification procedure](uploads/ce24124bd1d980f2ae2bdeff1d849086/pathcheck-dark.jpg)

![The routes seen in BGP for AS8283, checked against the ASPAs](uploads/ec9e474211dad2dc5d5508cabebef31c/routes-dark.jpg)

![The ASPA quality section: errors, warnings and notes](uploads/a6365a308d04b5f233f911e2f1f68bde/quality-dark.jpg)

## Project links

- Repository: see the project home page (README, <a href="https://gitlab.dei.unipd.it/Antonio-Prado/aspa-explorer/-/blob/main/CHANGELOG.md" target="_blank" rel="noopener">changelog</a>, <a href="https://gitlab.dei.unipd.it/Antonio-Prado/aspa-explorer/-/blob/main/CONTRIBUTING.md" target="_blank" rel="noopener">contributing</a>, <a href="https://gitlab.dei.unipd.it/Antonio-Prado/aspa-explorer/-/blob/main/SECURITY.md" target="_blank" rel="noopener">security policy</a>)
- Releases: <a href="https://gitlab.dei.unipd.it/Antonio-Prado/aspa-explorer/-/releases" target="_blank" rel="noopener">https://gitlab.dei.unipd.it/Antonio-Prado/aspa-explorer/-/releases</a>
- License: MIT

[![DEI, Department of Information Engineering, University of Padova](uploads/2640d338465210ce5d9c45a4f8832dbb/dei-logo.png){height=40}](https://www.dei.unipd.it)
&nbsp;&nbsp;&nbsp;
[![FreeBSD](uploads/8f2cf85bfb7edd843cc6ab880dae3ba2/freebsd-logo.png){height=40}](https://www.freebsd.org)
&nbsp;&nbsp;&nbsp;
[![Routinator, by NLnet Labs](uploads/5a4838cc4617f55fa728cd3dd1c72bd5/routinator-avatar.png){height=40}](https://nlnetlabs.nl/projects/routinator/)
&nbsp;&nbsp;&nbsp;
[![vi, the text editor](uploads/ce7507040df04d85e491daf229a9c5c2/vi-logo.svg){height=32}](https://en.wikipedia.org/wiki/Vi_%28text_editor%29)
