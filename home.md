![ASPA Explorer](uploads/e607b72f77db416f7821d2b75f00f315/logo.svg){height=80}

# ASPA Explorer

Explore, check and follow the validated **ASPA** (Autonomous System Provider Authorization) objects of the RPKI, as seen by two validators, [Routinator](https://github.com/NLnetLabs/routinator) and [Fort](https://github.com/NICMx/FORT-validator), watched over RTR as routers see them: lookups, AS path and route checks, routing incidents, statistics, feeds, badges, an API and notifications.

**Live site:** <https://aspa.ping6.it/> · **In-app guide:** <https://aspa.ping6.it/guide.html> · **API:** <https://aspa.ping6.it/api.html> · **Statistics:** <https://aspa.ping6.it/statistics.html> · **Status:** <https://aspa.ping6.it/status.html> · **Incidents:** <https://aspa.ping6.it/incidents.html> · **Examples:** <https://aspa.ping6.it/examples.html> · **Validator:** <https://rpki.ping6.it/> · **Privacy:** <https://www.unipd.it/en/privacy>

![The home page: the network of the visitor first, then the search and the four areas of the site](uploads/89234fc624353c329afed697094f7322/home-light.jpg)

![Looking up AS680: the answer first, then the tabs](uploads/ec58a9ba86206d6e9b9759e2d5f315bf/lookup-light.jpg)

## In this wiki

| Page | What it covers |
|---|---|
| [User guide](User-guide) | How the interface works, how to [check an AS path](User-guide#checking-an-as-path), what each number means, where the data comes from |
| [Accessibility](Accessibility) | What is in place, known limitations, how to report a barrier |
| [Deployment](Deployment) | How to run your own instance |

## At a glance

**Look up and check**

- Look up any AS: its own ASPA, every ASPA that names it as a provider, its history and the quality findings; every AS has a page of its own.
- Check an AS path against the ASPA verification procedure, hop by hop, with the reason for a Valid, Unknown or Invalid verdict.
- Check the routes that the RIPE RIS collectors see for a prefix or an AS: the prefixes against the ROAs, the AS paths against the ASPAs, the valleys that the ASPAs prove, with a *why?* that reads the registry and says whether it is probably a gap in an ASPA, which neighbours look like providers of the origin (read against its IRR object and CAIDA), and the tromboning, measured with traceroutes from probes of Globalping and RIPE Atlas in its country.
- Write your own ASPA with the examples page and its checker.

**Follow**

- Recent changes, an Atom feed of them and the history of one AS; a feed and a badge for every AS.
- Notifications by e-mail or signed webhook.

**Numbers**

- A home page that opens on the network of the visitor (whether it has an ASPA); an Adoption page with the charts of the ASPAs (over time, by RIR, providers per ASPA, most-named providers) and the adoption by size of the network, RIR and country, with the largest transit networks without an ASPA.
- ASPA quality: checks that point at likely mistakes in the ASPAs (contradictions, private AS numbers, mutual providers, providers no collector sees, expiring objects).
- The valleys of the day in the routes of 33 collectors, the invalid announcements as they happen, three validators compared, the validator as a router sees it (an independent RTR client follows the Routinator and the Fort of the site and two public caches, with an anomaly detector on the syncs), and an Incidents page that puts the ASPAs next to the routing incidents of one collector.
- A status page, and a dot in the menu, with the freshness of each piece of data.
- The whole list of ASPAs as a CSV or JSON download, for one RIR or all, and a public JSON API with an OpenAPI description.

**The project**

- English interface and guide, light and dark themes, keyboard operable (tabs included).
- Plain code: a static page with no build step, small Node.js services with no npm packages and a small Python recorder for the Incidents page; no cookies.

![The Adoption page in the dark theme: ASPAs over time, stacked by RIR](uploads/abce07fd1874c7bfff88d0b0c7287d4c/statistics-dark.jpg)

![Checking the AS path 3356 1299 680 against the ASPA verification procedure](uploads/1141a94f86e789fb71744831b00eb865/pathcheck-dark.jpg)

![The routes seen in BGP for AS3333: its prefixes checked against the ROAs, then the AS paths checked against the ASPAs](uploads/55c7a451b94f8488421e52b4baa793a9/routes-dark.jpg)

![The ASPA quality section: errors, warnings and notes](uploads/3cb27dc8f5444bf9598d5ff810194462/quality-dark.jpg)

![Adoption: the largest transit networks without an ASPA](uploads/c9b4e1b08b8265c750bfdcd5dc8033c0/adoption-dark.jpg)

![The neighbours of AS41327, read against its IRR object and CAIDA](uploads/7d179aebcfc5d3fcdaac168ad57c4216/neighbours-dark.jpg)

![Share and follow: page, feed and JSON of an AS, notification form and badge](uploads/847e99b4f46b94ca458ca93160d18201/share-light.jpg)

![The routing registry of AS41327: the IRR object, CAIDA and the ASPA side by side](uploads/11ac8ae2a28bed12884ccce26e2a078e/irr-dark.jpg)

![Check many paths at once: the verdict and the reason for each path](uploads/92ab120414fc18366666675a05ac0894/bulk-dark.jpg)

![The status page: availability by month and alerts](uploads/d90b3a079ff6d85a6fe1b940502f4836/status-months-light.jpg)

![The Incidents page: the verdicts of the ASPAs on the routing incidents of one collector, by type](uploads/6925dbf03d44b451d78900be94eec7bc/incidents-dark.jpg)

## Project links

- Repository: <a href="https://github.com/Antonio-Prado/aspa-explorer" target="_blank" rel="noopener">github.com/Antonio-Prado/aspa-explorer</a> (README, <a href="https://github.com/Antonio-Prado/aspa-explorer/blob/main/CHANGELOG.md" target="_blank" rel="noopener">changelog</a>, <a href="https://github.com/Antonio-Prado/aspa-explorer/blob/main/CONTRIBUTING.md" target="_blank" rel="noopener">contributing</a>, <a href="https://github.com/Antonio-Prado/aspa-explorer/blob/main/SECURITY.md" target="_blank" rel="noopener">security policy</a>)
- Releases: <a href="https://github.com/Antonio-Prado/aspa-explorer/releases" target="_blank" rel="noopener">https://github.com/Antonio-Prado/aspa-explorer/releases</a>
- License: MIT

[![DEI, Department of Information Engineering, University of Padova](uploads/2640d338465210ce5d9c45a4f8832dbb/dei-logo.png){height=40}](https://www.dei.unipd.it)
&nbsp;&nbsp;&nbsp;
[![FreeBSD](uploads/8f2cf85bfb7edd843cc6ab880dae3ba2/freebsd-logo.png){height=40}](https://www.freebsd.org)
&nbsp;&nbsp;&nbsp;
[![Routinator, by NLnet Labs](uploads/5a4838cc4617f55fa728cd3dd1c72bd5/routinator-avatar.png){height=40}](https://nlnetlabs.nl/projects/routinator/)
&nbsp;&nbsp;&nbsp;
[![vi, the text editor](uploads/ce7507040df04d85e491daf229a9c5c2/vi-logo.svg){height=32}](https://en.wikipedia.org/wiki/Vi_%28text_editor%29)
&nbsp;&nbsp;&nbsp;
❤️


