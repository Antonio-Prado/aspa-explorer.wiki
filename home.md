<img src="uploads/e607b72f77db416f7821d2b75f00f315/logo.svg" alt="ASPA Explorer" height="80">

# ASPA Explorer

Explore, check and follow the validated **ASPA** (Autonomous System Provider Authorization) objects of the RPKI, as seen by two validators, [Routinator](https://github.com/NLnetLabs/routinator) and [Fort](https://github.com/NICMx/FORT-validator), watched over RTR as routers see them: lookups, AS path and route checks, routing incidents, statistics, feeds, badges, an API and notifications.

**Live site:** <https://aspa.ping6.it/> · **In-app guide:** <https://aspa.ping6.it/guide.html> · **API:** <https://aspa.ping6.it/api.html> · **Statistics:** <https://aspa.ping6.it/statistics.html> · **Status:** <https://aspa.ping6.it/status.html> · **Incidents:** <https://aspa.ping6.it/incidents.html> · **Examples:** <https://aspa.ping6.it/examples.html> · **False positives:** <https://aspa.ping6.it/false-positives.html> · **Validator:** <https://rpki.ping6.it/> · **Privacy:** <https://www.unipd.it/en/privacy>

![The home page: the network of the visitor first, then the search and the four areas of the site](uploads/6b2f617dad9201d7798a516dde500f0c/home-light.jpg)

![Looking up AS680: the answer first, then the tabs](uploads/455d94d2d595bd042f7b445c8cdb969d/lookup-light.jpg)

**No guarantee.** Everything this site gives, its pages, its API, the alerts and the messages by mail or webhook, is offered as it is, on a best-effort basis and with no guarantee of any kind. The data can be late, incomplete or wrong, and a message can be late or never arrive. Nothing here should be the only ground for a decision on a network: whoever uses it is expected to check the data on their own.

## In this wiki

| Page | What it covers |
|---|---|
| [User guide](User-guide) | How the interface works, how to [check an AS path](User-guide#checking-an-as-path), what each number means, where the data comes from |
| [Accessibility](Accessibility) | What is in place, known limitations, how to report a barrier |
| [Deployment](Deployment) | How to run your own instance |

## At a glance

**Look up and check**

- Look up any AS: its own ASPA, every ASPA that names it as a provider, its history and the quality findings; every AS has a page of its own.
- See whether the other side of an ASPA agrees: for each provider that an ASPA names, what that provider declares in the routing registry, what CAIDA infers and the exchange points where both networks are.
- Check an AS path against the ASPA verification procedure, hop by hop, with the reason for a Valid, Unknown or Invalid verdict.
- Check the routes that the RIPE RIS collectors see for a prefix or an AS: the prefixes against the ROAs, the AS paths against the ASPAs, the valleys that the ASPAs prove, with a *why?* that reads the registry and says whether it is probably a gap in an ASPA, which neighbours look like providers of the origin (read against its IRR object and CAIDA), and the tromboning, measured with traceroutes from probes of Globalping and RIPE Atlas in its country.
- Write your own ASPA with the examples page and its checker.

**Follow**

- Recent changes, an Atom feed of them and the history of one AS; a feed and a badge for every AS.
- Notifications by e-mail or signed webhook.

**Numbers**

- A home page that opens on the network of the visitor (whether it has an ASPA); an Adoption page with the charts of the ASPAs (over time, by RIR, providers per ASPA, most-named providers) and the adoption by size of the network, RIR and country, with the largest transit networks without an ASPA.
- ASPA quality: checks that point at likely mistakes in the ASPAs (contradictions, private AS numbers, mutual providers, providers no collector sees, expiring objects).
- The valleys of the day in the routes of 50 collectors, the invalid announcements as they happen, five validators compared, the validator as a router sees it (an independent RTR client follows the Routinator and the Fort of the site and twelve caches run by others, with an anomaly detector on the syncs and each cache set next to the others), an Incidents page that puts the ASPAs next to the routing incidents of one collector, and a False positives page that measures how many of the routes the ASPAs prove Invalid come from an ASPA that forgot a provider.
- A status page, and a dot in the menu, with the freshness of each piece of data.
- The whole list of ASPAs as a CSV or JSON download, for one RIR or all, and a public JSON API with an OpenAPI description.

**The project**

- English interface and guide, light and dark themes, keyboard operable (tabs included).
- Plain code: a static page with no build step, small Node.js services with no npm packages and a small Python recorder for the Incidents page; no cookies.

![The Adoption page in the dark theme: ASPAs over time, stacked by RIR](uploads/30bc8aceb74315fb74a3357a50648eb3/statistics-dark.jpg)

![Checking the AS path 3356 1299 680 against the ASPA verification procedure](uploads/ebcb7a4f99f43536f8390e07f8a0d96c/pathcheck-dark.jpg)

![The routes seen in BGP for AS3333: its prefixes checked against the ROAs, then the AS paths checked against the ASPAs](uploads/d55a313ba1b2ae386e1dcc7d3f605f72/routes-dark.jpg)

![The ASPA quality section: errors, warnings and notes](uploads/383cdd34191d551c4c01c94c64486c95/quality-dark.jpg)

![Adoption: the largest transit networks without an ASPA](uploads/e0120967cb6a9ce8bc13a4a4753a80f5/adoption-dark.jpg)

![The neighbours of AS41327, read against its IRR object and CAIDA](uploads/d468edd6a3a2fa14e8feb9eb6e578951/neighbours-dark.jpg)

![Share and follow: page, feed and JSON of an AS, and the notification form](uploads/c788e7bc671ea40e7c2399d233500bcb/share-light.jpg)

![The routing registry of AS41327: the IRR object, CAIDA and the ASPA side by side](uploads/aac2742cacfa61dc362b19446e92af75/irr-dark.jpg)

![Check many paths at once: the verdict and the reason for each path](uploads/aecbf2473d7e246c48aa49d28e9ae7c1/bulk-dark.jpg)

![The status page: availability by month](uploads/f86a48ee622a3265e1723d9a9775c287/status-months-light.jpg)

![The Incidents page: the verdicts of the ASPAs on the routing incidents of one collector, by type](uploads/88f2d09073f9c4ced65a651756cf63ad/incidents-dark.jpg)

## Project links

- Repository: <a href="https://github.com/Antonio-Prado/aspa-explorer" target="_blank" rel="noopener">github.com/Antonio-Prado/aspa-explorer</a> (README, <a href="https://github.com/Antonio-Prado/aspa-explorer/blob/main/CHANGELOG.md" target="_blank" rel="noopener">changelog</a>, <a href="https://github.com/Antonio-Prado/aspa-explorer/blob/main/CONTRIBUTING.md" target="_blank" rel="noopener">contributing</a>, <a href="https://github.com/Antonio-Prado/aspa-explorer/blob/main/SECURITY.md" target="_blank" rel="noopener">security policy</a>)
- Releases: <a href="https://github.com/Antonio-Prado/aspa-explorer/releases" target="_blank" rel="noopener">https://github.com/Antonio-Prado/aspa-explorer/releases</a>
- License: MIT

[<img src="uploads/2640d338465210ce5d9c45a4f8832dbb/dei-logo.png" alt="DEI, Department of Information Engineering, University of Padova" height="40">](https://www.dei.unipd.it)
&nbsp;&nbsp;&nbsp;
[<img src="uploads/8f2cf85bfb7edd843cc6ab880dae3ba2/freebsd-logo.png" alt="FreeBSD" height="40">](https://www.freebsd.org)
&nbsp;&nbsp;&nbsp;
[<img src="uploads/5a4838cc4617f55fa728cd3dd1c72bd5/routinator-avatar.png" alt="Routinator, by NLnet Labs" height="40">](https://nlnetlabs.nl/projects/routinator/)
&nbsp;&nbsp;&nbsp;
[<img src="uploads/ce7507040df04d85e491daf229a9c5c2/vi-logo.svg" alt="vi, the text editor" height="32">](https://en.wikipedia.org/wiki/Vi_%28text_editor%29)
&nbsp;&nbsp;&nbsp;
❤️


