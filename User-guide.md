# User guide

This page follows the guide that ships with the page at <https://aspa.ping6.it/guide.html>, with screenshots. The in-app guide is the reference and may be newer.

[[_TOC_]]

## What you are looking at

An **ASPA** (Autonomous System Provider Authorization) is a signed object published in the RPKI. In it, a *customer* AS lists the ASes that are allowed to act as its upstream *providers*. Routers that validate AS paths use these lists to spot route leaks and some forged paths.

ASPA Explorer shows every ASPA that a Routinator validator currently considers valid. Nothing is edited or interpreted: the page reads the validator's output and presents it so you can search it and see the big picture.

The menu has four areas, one page each, named after what you do there: **Look up** (an AS, an AS path, the routes of an AS in BGP), **Adoption** (the state of ASPA: the numbers and the charts first, the long tables under *Go deeper*), **Right now** (the invalid announcements as they happen, the valleys of the day, the validators compared and the RTR caches) and **Incidents**. Each area has a colour, which marks it in the menu, at the top of its pages and on its card in the home page, and is used for nothing else. The guide, the examples, the API and the status follow, and every page ends with the list of the pages. Under the title of each page one line says what the page is for.

![The home page: the network of the visitor first, the search with the other tools next to it, the ASPAs validated today and the four areas of the site](uploads/89234fc624353c329afed697094f7322/home-light.jpg)

The home page opens on the network you are on: whether the AS that announces your address has an ASPA, with a link to its page and, if it has none, to what it should publish. The lookup happens on the server of the site, and an address that no route covers gets no answer. Then come the search, which opens the page of an AS, with the links to the check of an AS path, to the routes of an AS in BGP and to the examples; the ASPAs validated today, with how many of the networks seen in BGP have one; and the four areas, each with a line on what is there.

On the **Look up** page three tabs, **An AS**, **An AS path** and **Routes in BGP**, hold the three tools, one at a time; the result appears under the tool. The tabs work with the arrow keys, Home and End. Every address keeps working: `/#AS680` opens the page of the AS, `/#path=…` the path check, `/#routes=…` the routes, and `/#changes` and `/#quality` open their tabs on the Adoption page. The full list of ASPAs is a download on the API page (an old `#all` link goes there).

## Looking up an AS

Type an AS number in the box at the top and press **Look up**. All of these are accepted: `AS680`, `as 680` and `680`. AS numbers go up to 4294967295. Anything else shows a short hint instead of a result.

The result has a header with the AS number and two outside links, *bgpthingy* and *RIPEstat*, that open in a new tab. Below it are two columns:

**Its own ASPA**
: The providers that this AS authorises, shown as clickable chips. For each ASPA object the page also lists the RIR (the trust anchor it comes from), its validity period (*not before* to *not after*) and the repository address of the signed object. If the AS has not published an ASPA, the page says so: its upstream relationships cannot be verified.

**Named as a provider**
: Every ASPA, from any customer, that lists this AS as a provider, with the number of such ASPAs. The list is empty for ASes that nobody names as a provider.

Below the two columns, **History** lists every change of the AS's own ASPA since 12 October 2023 and the day an ASPA first named it as a provider, and **Quality** the findings of the quality checks about the AS's own ASPA.

Long lists are cut after a few dozen chips; use **+N more** to expand them. Click a chip for a quick look at that AS; with <kbd>Ctrl</kbd>, <kbd>Cmd</kbd> or <kbd>Shift</kbd> the click opens its page.

An `AS0 · no transit providers` chip is not a link. It is the way an AS declares that it has no transit providers, as networks at the top of the hierarchy do. In the wording of the IETF drafts it is an *AS0 ASPA*: "a statement by the registering AS that it has no transit providers" ([draft-ietf-sidrops-aspa-verification](https://datatracker.ietf.org/doc/draft-ietf-sidrops-aspa-verification/), section 4), which the [ASPA profile](https://datatracker.ietf.org/doc/draft-ietf-sidrops-aspa-profile/) allows only as the single element of the list (section 3.3). It does not say that the AS has no peers: it says that it buys transit from nobody.

**Recent checks.** When you come back to an AS that you looked up before, a line at the top says what changed since then (providers added or dropped, an ASPA that appeared or went away, how many more or fewer ASPAs name it as a provider), and the list *Recent checks*, in the corner of the tools, shows the last twenty ASes and paths that you checked, each with what is different now. The list is kept in the local storage of your browser and nowhere else: nothing is sent to the site or to anybody, nobody else sees it, and *Clear the list* deletes it.

![Looking up AS680 in the light theme: the answer first, then the tabs with its ASPA, its routes, its history, the registry and the alerts](uploads/ec58a9ba86206d6e9b9759e2d5f315bf/lookup-light.jpg)

**A quick look at any AS.** A click on the name of an AS, in a table, a list of providers or a path, opens a small window with what the site knows about it: whether it publishes an ASPA and with which providers, how many ASPAs name it as a provider, whether the route collectors see it, the findings on its ASPA and its last change, with a link to its page. The names in the window open the next one. <kbd>Escape</kbd> closes it; a click with <kbd>Ctrl</kbd>, <kbd>Cmd</kbd> or <kbd>Shift</kbd> goes straight to the page of the AS, as before. The window asks this site for one small file (`/api/v1/as/<number>`) and nothing else.

![The quick look at AS3356: no ASPA, named as a provider by 229 ASPAs, seen in BGP](uploads/ea061c605a6e7b0353de2c93e738f93e/peek-light.jpg)

## The overview

### The five tiles

| Tile | Meaning |
|---|---|
| **ASPAs** | Customer ASes that have a valid ASPA. |
| **Provider ASes** | Distinct ASes that appear as a provider in at least one ASPA. `AS0` is not counted. |
| **Median providers** | The middle value of the number of providers per ASPA, with the size of the largest provider set underneath. |
| **AS0 ASPAs** | ASPAs whose only provider is `AS0`: the customer declares that it has no transit providers. |
| **Coverage** | The share of the ASes seen by the RIPE RIS route collectors that have an ASPA, with the number of ASes underneath. |

### The charts, on the Adoption page

The charts are on the [Adoption page](https://aspa.ping6.it/statistics.html). The links under its title go to its parts; who has an ASPA, by size of the network and by RIR, is in two tabs, and each box under *Go deeper* says the question it answers. *ASPAs by RIR*, *Providers per ASPA* and *Most-named providers* are in the first of those boxes, *The ASPAs by RIR and by provider*.

| Chart | Meaning |
|---|---|
| **ASPAs over time** | How the ASPAs evolved day by day since 12 October 2023. *Show* chooses what is drawn: the ASPAs stacked by RIR (AFRINIC has published none so far), their total, the provider ASes, the median providers per ASPA, the no-provider ASPAs, or the *coverage* (the share of the ASes seen in BGP that have an ASPA; one sample a week before 16 October 2026). *Period* narrows the chart to the last 12 months or 90 days, and the logarithmic scale (single-line charts, except the coverage) makes a small start and a steep rise readable together. Hover over the chart, or focus it and use the arrow keys (*Page Up*, *Page Down*, *Home* and *End* go further), to read a single day; *Show as a table* lists the last day of each month and the daily data can be downloaded as CSV or JSON. Up to 15 October 2026 the days are computed from the daily output of the [RIPE NCC RPKI repository archive](https://ftp.ripe.net/rpki/), then a daily snapshot of the validator behind the page is added; a few days with a partial or missing archive are left out. |
| **ASPAs by RIR** | How many ASPAs each trust anchor (AFRINIC, APNIC, ARIN, LACNIC, RIPE NCC) validates. Each ASPA is counted once, under the trust anchor of its first source object. The percentage in the tooltip is relative to all ASPAs. |
| **Providers per ASPA** | How many providers each customer declares, from 1 to 9 and then *10+*. An ASPA with `AS0` counts as one provider. |
| **Most-named providers** | The ten ASes that appear in the most ASPAs as a provider. Select a bar to look that AS up. |

Hover over a bar or column, or move the keyboard focus onto it, to see the exact value in a tooltip.

## Checking an AS path

The **Check an AS path** box applies the ASPA verification procedure to a path and shows why it passes or fails. It runs in your browser, on the ASPA objects listed on the page: nothing you type is sent anywhere.

![Checking the AS path 3356 1299 680: the verdict and the hop-by-hop table](uploads/1141a94f86e789fb71744831b00eb865/pathcheck-dark.jpg)

Paste the path as your router shows it, with the **neighbour first and the origin last**, for example `3356 1299 680` (a leading `AS` is optional), and say where the route comes from:

**A provider (downstream check)**
: The route was received from a provider. A valid path climbs from the origin through customer-to-provider hops, may have one lateral hop at the top, and then descends. The verdict combines an *up-ramp* (counted from the origin) and a *down-ramp* (counted from the neighbour).

**A customer or a peer (upstream check)**
: The route was received from a customer or a peer. Every hop, from the origin to the neighbour, must be a customer-to-provider hop.

For each pair of adjacent ASes, the *Up-ramp check* column shows whether the ASPA of the AS nearer the origin lists the other as a provider, and the *Down-ramp check* column whether the ASPA of the AS nearer the neighbour lists the other: *lists* (✓), *does not list* (✗) or *has no ASPA* (?). Both columns are always there: the upstream check reads the first only, and a line under the verdict says what the check of the other direction would make of the same path. A line under the table gives the length of each ramp: how many ASes are certain and how many are possible at most.

An AS whose ASPA contains only `AS0` declares that it has no transit providers, as a network without transit does. The procedure treats it like any other ASPA, one with an empty list: every hop that would climb from that AS is refused (*declares no provider*), so the AS can only be the top of a path. A route from a provider may still have its one lateral hop there, from that AS to a peer.

When the two ramps do not meet, the page names the ASes left between them and the two ASes whose ASPAs close them in, and gives the two readings: a route leak (with one AS in the middle, that AS passed on a route between two networks that both say it is not their provider), or an ASPA that misses a real provider, with the verdict that the path would have if the provider were added. An AS that declares no provider cannot be missing one.

| Verdict | Meaning |
|---|---|
| **Valid** | The attested hops are enough to show that the path has the expected shape. |
| **Unknown** | No hop is attested as wrong, but some ASes publish no ASPA, so the path cannot be proven valid. |
| **Invalid** | The attested hops prove that the path cannot have the expected shape: for a route from a customer or a peer, one hop attested as not customer-to-provider is enough; for a route from a provider it takes one on each side, so that the climb and the descent cannot meet. The path contains a valley, which is how a route leak, a forged path segment or a gap in the ASPAs looks. |

Limits: repeated ASes (prepending) are removed before checking; paths with an AS_SET are not accepted (the procedure treats them as Invalid); the neighbour check and route-origin validation are not part of this tool; and the result reflects the validated ASPA snapshot shown on the page, not your own router's view. The procedure follows the IETF draft [BGP AS_PATH Verification Based on ASPA Objects](https://datatracker.ietf.org/doc/draft-ietf-sidrops-aspa-verification/), which is still work in progress. A result can be shared with a link such as `https://aspa.ping6.it/#path=3356+680&from=up`.

**Many paths at once.** Under the form, *Check many paths at once* takes one path on each line (for example the paths of a `show bgp` printed by a script; a prefix in front of a path is kept in the table; empty lines and lines starting with `#` are skipped, up to 5000 lines) and gives the verdict and a few words of reason for each, with the totals. The table can be downloaded as CSV or JSON; nothing is sent anywhere for that, it is made in your browser.

![Check many paths at once: the verdict and the reason for each path, and the totals](uploads/080ce69e75af79df04405548c14124e6/bulk-dark.jpg)

**Sharing a result.** *Share this result*, under the result of a path check, of many paths or of the comparison of IPv4 and IPv6, turns it into a link such as `https://aspa.ping6.it/r/0123456789abcdef0123456789abcdef` that you can send to a colleague or cite. The page of the link shows the result as it was, with the time and the data it was computed with, and, except for many paths, a link to run the same check again with today's data.

![A shared result: the summary, the table of paths and the note that the result is frozen and not signed](uploads/6bdb5ab6d8fd7d5fb3e172d0f33c8a07/report-dark.jpg)

What is kept is exactly what the page sends when you press the button: a title, a few sentences and a table, written by the page and checked by the service (plain text only, up to 500 table rows and 200 KB). It is kept for 30 days and then deleted. Anybody who has the link can read it, so do not share a result you would not show. The service does not store the address of the visitor: it only counts it in memory, 20 links an hour, to limit abuse. The link is not signed and the service cannot check what it is sent: a report is what its author wrote, and anybody can write one, so treat it as a claim and run the check again to see the real result. The report is also available as JSON at `/api/v1/reports/<id>`.

## Checking the routes seen in BGP

![The routes seen in BGP for AS3333: its prefixes checked against the ROAs, then the AS paths checked against the ASPAs](uploads/afe703d9e6b6a14b5a420a127979436f/routes-dark.jpg)

The **Routes seen in BGP** tab takes a prefix (`193.0.0.0/21`), an address (`193.0.0.1`, alone or as a /32 or /128: the routes of the most specific prefix that covers it) or an AS number (`AS3333`), fetches the routes that the [RIPE RIS](https://ris.ripe.net/) route collectors saw at the last reading of RIPEstat, and applies the ASPA verification to every distinct AS path. For an AS the routes are the ones it originates.

The routes are a **snapshot**, which can be hours old: the line above the verdicts says when it was taken and how long ago, and a notice appears when it is more than an hour old, because a route announced or withdrawn since then is not in it. **Compare with the looking glass** reads, only when you press it, what the feeders of the collectors hold *now* (RIPEstat `looking-glass`, one request for each of the 24 shortest prefixes of the snapshot, four at a time) and lists the prefixes whose origins changed: *no longer announced by* an AS, or *now also by* another. A prefix that is gone from the looking glass may still be announced where the collectors do not see it.

The result is a count of valid, unknown and invalid routes and a table of the distinct paths, invalid first, with the reason (the two ASes where the valley lies, or the first ASes that publish no ASPA) and a *details* button that opens the hop-by-hop check of that path right under the row (*hide details* closes it), with a link to open it in the AS path check. The **downstream** procedure is used, because most of the networks that feed a route collector send it their full table, as a provider does to a customer, and that includes routes they learned from their own providers (the upstream procedure would wrongly call those leaks). A path is invalid when it contains a valley: the climb from the origin and the descent from the neighbour do not meet. Paths with an AS_SET are left out. For an AS with too many prefixes to load at once, the page reads the routes of its 24 shortest prefixes (two thirds IPv4, one third IPv6) and says so; check one prefix to see the routes of the others.

Above the paths, **Origin validation (ROAs)** checks every distinct prefix and origin of the routes against the ROAs that the validator has validated, the way a router does route origin validation: *valid* (a ROA matches the origin and the length), *not found* (no ROA covers the prefix) or *invalid* (a ROA covers it but for another AS, or the prefix is longer than the ROA allows). The invalid ones are listed with the reason. At most 200 prefix and origin pairs are checked each time; the line above the tiles says when there are more. The ROA tells whether the origin is authorised for the prefix, the ASPA whether the path to it makes sense.

Above the table of the paths, the **neighbours of the origin** table lists the AS right before the origin in each path, how many routes go through it, whether the origin's ASPA lists it and how many of its routes are valid or unknown; a note under it names the neighbours that carry invalid routes, and another the providers that the ASPA lists but the routes do not show. Its **Evidence** column that says which of them look like providers of the origin, judged from the routes themselves. A button above the table, **Read what the registry says about these neighbours**, asks the RIPE database for the IRR object of the origin (one request, only when you press it) and reads it next to CAIDA, and the column is rewritten for every neighbour: *confirmed* (listed in the ASPA, and the IRR object, CAIDA or the routes say that it is a provider), *only the ASPA* (listed, and nobody else says so), *probably missing* (not listed, and the IRR object declares it as transit, or three sources agree), *maybe missing* (not listed, one source says it), or *not a provider?* (not listed, and the object describes it as a peer, a customer or an exchange point). The sources, and the objections, are written under the label, and a sentence says which providers the ASPA seems to miss. It is a reading, not a verdict: an IRR object is what its owner declared, and CAIDA infers from the routes.

![The neighbours of AS41327 after reading the registry](uploads/760a33b5a4a14ff92501a0b27317b8ae/neighbours-dark.jpg)

A neighbour counts as a provider when the route of the origin passes through it up to a Tier-1 network (the clique of the CAIDA relationships, which changes rarely): a peer, or a provider that is not asked to carry the route upwards, passes upwards only the routes that it learned from its customers, so a route that reaches a Tier-1 through a neighbour means that the origin is that neighbour's customer. A Tier-1 next to the origin is not a provider by position alone (Tier-1 networks peer with some others): it needs another Tier-1 on its left. Paths of two ASes say nothing, because the left AS is only the network that feeds the collector, and exchange-point ASes are left out of the paths. *Provider* means seen by at least three feeders and on at least a fifth of the informative paths, out of at least five paths of three ASes or more (with fewer, no label is given); *weak* means seen, but by fewer feeders or on a smaller share (a route leak can fake a little of it). **No evidence is not proof of a peer**: the collectors see only part of the Internet. When the ASPA of the origin does not list a neighbour with strong evidence, the page says so. The routes are the last table dump of the collectors, up to eight hours old.

When the ASPAs prove a path wrong, a **Valleys seen now** table groups the paths by the place of the valley: the two ASes it lies between, the ASes inside it (the ones to look at first), and how many paths, routes and feeders see it, with a link that opens the path in the path check. A valley is a route that came down from a provider or a peer and went up again: a route leak, a forged path or a gap in the ASPAs. The ASPAs prove it only where they are published, so paths of unknown verdict may hide others. And the valley can be the fault of an ASPA, not of a leaker: an ASPA that does not list one of its real providers makes valid routes look like valleys, so a valley is a lead, not a verdict.

The **why?** button next to each place reads what else is known about the hops that the ASPAs refuse (each is a customer and an AS that its ASPA does not list as a provider): the IRR objects of the ASes on both sides of each hop that the ASPAs refuse (asked of the RIPE database when you press it), CAIDA, and the paths that RIPEstat sees before the customer. It says *probably a gap in an ASPA* (the IRR object of the customer declares the provider as transit, or the provider's object announces ANY to it and CAIDA or RIPEstat agree), *possibly* (some evidence, with the objection written), *an exchange-point AS in the valley*, *nothing read here explains it* (not an accusation: it can still be an ASPA that misses a provider nobody declared, a leak or a forged path) or *not enough data*. It tries the ASPA of the customer with the provider added and says whether the path would stop being a valley, names who to ask, notes when the valley touches the AS that reports the path to the collector (which only listens, so nothing says that it passed the route on), and lists every hop with what the ASPAs, the IRR objects and CAIDA say about it.

![The table of valleys with the reading of one place](uploads/05be25b4e9789d88b63cc76ae63b27df/valley-why-dark.jpg)

![A starting point for the ASPA of AS12779](uploads/e1b94c9ab682a6180e5693943fe336d8/suggest-dark.jpg)

For an AS, **A starting point for the ASPA** follows the neighbours table: the providers with strong evidence are proposed (the ones the ASPA already lists stay, whether the routes show them or not, because a backup provider is invisible), the neighbours with weak evidence are only a lead to check by hand, and a field with the list is ready to copy. It is a proposal from what the collectors see, not a verdict: only the holder of the AS knows its upstreams. Check it with the checker of the examples page and publish it as that page explains.

**The routing registry (IRR).** Under the quality of the ASPA, *Routing registry (IRR)* reads the `aut-num` object of the AS and sets what its owner declared there next to the ASPA. A press on the button asks the RIPE database (`rest.db.ripe.net`) from your browser for the object of that AS number, and for the mirrors of the other registries that it serves (ARIN, APNIC, AFRINIC, LACNIC, JPIRR and RADB); nothing is asked before, and the RIPE NCC sees your address as any site you visit does. The page reads the import and export lines with the remarks that tell the sections: a neighbour that the AS accepts `ANY` from, in a part called transit, upstream or provider, is a **transit provider**; one that it announces `ANY` to, and does not accept `ANY` from, is a **customer** (a part called customers is not enough); one that it accepts `ANY` from and announces only a set of prefixes to, with no part to say what it is, is a **probable transit provider** (an exchange-point route server looks the same, so the exchange-point ASes of CAIDA are left out); an AS named only by `import-via` or `export-via` is an **intermediary**, in practice the route server of an exchange point; the others, which exchange sets of prefixes in both directions, are shown as *sets of prefixes only* and not as peers, because the object cannot tell a peer from a private link or from a service that is bought, such as DDoS scrubbing.

![The routing registry of AS41327: the transit providers its aut-num declares, the intermediaries, and the IRR object, CAIDA and the ASPA side by side](uploads/c28f3e07cdd2db3fec6340775d1d717b/irr-dark.jpg)

Next to it a table puts side by side the providers of the AS according to the object, to [CAIDA](https://www.caida.org/catalog/datasets/as-relationships/) (which infers the relationships from the routes, in a file rebuilt once a day) and to the ASPA, and says where two of the three agree against the third: when the object and CAIDA both call a neighbour a provider and the ASPA does not list it, the ASPA is the likeliest to be incomplete. It then says which transit providers of the object are not in the ASPA (the ASPA may miss a provider) and which providers of the ASPA the object does not call transit (the object may be out of date, or the ASPA may list more than it should). Without the sections of the remarks, a neighbour accepted from `ANY` is only a candidate, because a route server is accepted from `ANY` too. An object says what its owner declared and when; it is not a contract; and some registries (ARIN, for instance) keep only the name, with no import or export lines, which is said instead of guessing.

![Tromboning of AS41327: the result, and a row for each probe of Globalping and RIPE Atlas in Italy](uploads/143097beb60c93e116b454ba72d04d63/tromboning-dark.jpg)

![Tromboning over IPv4 and IPv6 on the same probes: the reading of each family first, then the comparison](uploads/33e8f280f7b5f4fda2ab871c5ff1978e/tromboning-pair-dark.jpg)

Above the table of the paths, the **Tromboning** box measures whether the route to the AS trombones. In the literature (Edmundson, Ensafi, Feamster and Rexford at Princeton, after Obar and Clement) a route trombones when it starts and ends in the same country but goes far away on the way, which they measure with traceroutes; it is a matter of geography and delay, and it has nothing to do with valleys: a perfectly valid path can trombone. BGP cannot tell it, and the country where an AS is registered is not where it works, so the page does not guess: the probes start in the country where the AS is registered (a menu lets you choose another one, and then the page gives the delays without a reading, because the bands are for two points of one country), which is an approximation and sometimes a bold one (an AS can work elsewhere, or in several countries, and the address that is measured may not be in that country; then a long delay is the distance, not a trombone), and the measurement below tells.

**Where the delays come from.** There is no single threshold in the literature. The [LACNIC 2022 Connectivity Study](https://imasd.lacnic.net/reportes/interconexion/lacnic-estudio_trafico_%20pais_lac-en.pdf) (Formoso and Cicileo, 2023) finds that the round trips that stay inside a country are mostly below 50 ms, uses 20 ms to tell two nearby addresses apart, and notes that in Brazil and Argentina the measurements that leave the country are typically above 100 ms. [Shah, Fontugne and Papadopoulos](https://arxiv.org/pdf/1606.05047) confirm detours seen in BGP with traceroutes, by the countries of the hops and by a rise of the delay of ten times or more between two hops ([summary on RIPE Labs](https://labs.ripe.net/author/anant_shah/using-ripe-atlas-to-validate-international-routing-detours)); the detours between close countries, such as Italy and France, were missed by the delay. [Edmundson and others](https://arxiv.org/pdf/1605.07685) measured the detours of paths through surveillance states with traceroutes and geolocation. The bands used here (up to 50 ms, up to 100 ms, 100 ms and more) follow those figures; they are a reading, not a standard.

**Measure it now** runs a traceroute from probes in the country of the AS, up to twelve of [Globalping](https://globalping.io/) and up to eight of [RIPE Atlas](https://atlas.ripe.net/) (a menu next to the button chooses one platform or both), towards an address of one of its prefixes. Each hop is mapped to its network by RIPEstat and shown with its delay. A table has one row for each probe, the slowest first, with the median in the first row: the networks on the way, the round trip from the first public address (net) and to the end (total), and a reading (normal up to about 50 ms, longer than it should be above, a trombone at 100 ms or more, supposing that the target is in the country of the probes). Nothing starts until you press the button; Globalping, RIPEstat, RIPE Atlas and PeeringDB see your address and what is asked, and the test counts against the hourly limit of your address at Globalping and at this site.

**IPv4 and IPv6, on the same probes.** When the AS has a prefix of each family in the routes, *Compare IPv4 and IPv6 on the same probes* runs the traceroute over IPv6 first and then over IPv4 on the very same probes. The page gives the median round trip of each family and their difference, how many probes are faster over each, and for each probe the networks that the packet crosses over IPv4 and over IPv6. The two addresses are different addresses of the same AS, not the same host, and a difference of a few milliseconds is noise. It uses twice the measurements of a single run.

**The probes of RIPE Atlas.** A measurement on RIPE Atlas costs credits of an account, so the site creates them with its own: a small service behind the web server checks that the address to aim at is inside a prefix that the AS announces (RIPEstat), chooses up to eight connected public probes of the country, one for each network, and creates the traceroutes and pings from the same probes to anchors of RIPE Atlas. The page reads the results, which are public, from RIPE Atlas. The service allows six tests an hour for each address (an IPv6 address counts with its /64), 150 measurements a day for everybody (a request that is refused does not use them) and three at a time; when they are used up, a test with both platforms runs on Globalping only.

**Where the probes are.** The reading also supposes that each probe is where it is said to be. Globalping places a probe by the address it connects from, with five geolocation sources (ipinfo, IP2Location, MaxMind, RIPE IPmap and Fastly), and such sources can be wrong. For RIPE Atlas, whose hosts place their probes on a map, [Izhikevich and others](https://doi.org/10.1145/3777912.3839804) (IMC 2026) compared the round trips to the DNS root servers with the speed of light in fibre and found that 2.4% of the probes could not be where they were said to be, about half of them more than 1,000 km away; the error spreads to the tools that place addresses with those probes, RIPE IPmap among them. A probe that is not in the country makes a trombone that is not there.

**The check of the probes.** Each probe is checked against points whose place is known, with one rule: a round trip shorter than light in fibre (about 200 km in a millisecond) needs to go there and back from where the probe is said to be, less a margin, is impossible from that place, so the probe is elsewhere; it is left out of the reading and marked in the table, and the figures that prove it are in the details of the probe. Queues, slow answers and tunnels only add time, so they never make a probe look misplaced. The points are of three kinds:

- **Exchange points** (every probe, when its path crosses one): a hop that answers from the LAN of an exchange is on the other side of its switch; the page asks [PeeringDB](https://www.peeringdb.com/) for the prefixes of the LANs and the coordinates of their facilities, from your browser, once a day. Margin 100 km.
- **Anchors of RIPE Atlas**: the probes of RIPE Atlas ping up to three anchors of the country and one near each of eleven points of the world (a probe that is elsewhere shows it with a round trip too short to an anchor near where it really is); the probes of Globalping ping up to seven of them (three in the country, four in the world) if you tick the box under the button, which costs up to seven more measurements of your address for each probe. Margin 100 km.
- **Root servers, for the probes of RIPE Atlas**: the method of Izhikevich and others. Every probe of RIPE Atlas asks each DNS root server for `hostname.bind` every four minutes (public built-in measurements), and the name of the instance carries the code of its city or airport. Only the instances that the anchors confirm are used, and only the naming schemes of the operators are read (a resolver or a firewall that answers in their place is ignored; G, D and I are not read). Margin 300 km, because the place of an instance is read from the code of its city.

![Live updates going through AS9002, each with its ASPA verdict](uploads/36222f48c7f9b6e999d3a1a8b0db9fe0/live-dark.jpg)

**Watch the updates live.** For an AS, a panel opens a connection from your browser to [RIPE RIS Live](https://ris-live.ripe.net/) and checks every announcement with the ASPAs as it arrives, for the routes the AS originates or for the routes that go through it. It stops after five minutes or 300 announcements. RIPE sees your address, as for any site you visit; nothing goes through this site.

**Privacy.** Unlike the AS path check, this tab sends what you type, the prefix or the AS number, to [RIPEstat](https://stat.ripe.net/) from your browser, and receives the routes from there. The ROA checks are asked of this site (which asks the validator), one request per prefix and origin, so this site sees those prefixes and origins; they are not sent to anyone else. The rest happens only when you press its button: the *why?* button and the button that reads the registry ask the RIPE database and RIPEstat, the tromboning test asks the services named above, and the live watcher connects to RIPE RIS Live. The address `https://aspa.ping6.it/#routes=AS3333` opens the page with that check.

## The neighbourhood graph

![The neighbourhood graph of AS12779 with the neighbours that the routes show](uploads/756ef2b7dd4e4011e6349737797e9cb6/graph-dark.jpg)

On the page of an AS, under the routing registry, **Show its neighbourhood as a graph** draws the providers of its ASPA above it and the ASes whose ASPA names it as a provider below it (an AS on both sides is a single red box: the two list each other). A row shows as many ASes as fit, up to nine, and a *+N more* box for the others. **Add the neighbours that the routes show** reads the routes and draws, on the right, the six most seen neighbours that the graph does not show yet, with the evidence about each: *looks like a provider, not in its ASPA*, or weak or no evidence. If every neighbour seen is already in the graph, the page says there is nothing to add.

## What if the ASPA listed other providers?

![What if the ASPA of AS12779 listed the proposed providers: the routes valid, unknown and invalid before and after, and the paths whose verdict changes](uploads/6fc40bcdc09621699ae6c76f574972f4/whatif-dark.jpg)

For an AS, under the proposal of the ASPA, *What if the ASPA of ASn listed…* repeats the check of the routes above as if the ASPA of that AS had the providers you type (the proposal is already in the box; `AS0` alone means no provider). Every other ASPA stays as published. It shows the routes that would be valid, unknown and invalid, before and after, and the paths whose verdict changes, most routes first. A route through a provider that you leave out becomes Invalid for the networks that check ASPAs, so it is the test to run before publishing. It checks the routes the collectors see now, from the same view as the table; it does not know the routes that only exist for customers or peers that the collectors do not see.

## Recent changes and the history of an AS

**Recent changes** lists, for each of the last 14 days, the ASPAs that appeared (*new*), changed their providers (the providers added are marked `+`, the ones dropped `-`) or disappeared. The changes are also in an [Atom feed](https://aspa.ping6.it/changes.atom), one entry for each of the last 30 days that had changes. The *History* block of a lookup shows every change of the AS's own ASPA and the day an ASPA first named it as a provider.

The changes since 12 October 2023 were reconstructed from the daily output of the RIPE NCC RPKI repository archive; since 16 October 2026 they come from the validator behind the page, which can show a brief disappearance when a repository was unreachable. The list is brought up to date every hour, so a new ASPA appears in the history within the hour. An ASPA that already existed on 12 October 2023 is shown as new on that day.

![Compare two dates for AS12779](uploads/d9f28ce136c58d9403774932c7b03e40/compare-dark.jpg)

On the page of an AS, **Compare two dates** shows what changed for it between two days: the providers its ASPA added or dropped, the ASPAs that began or stopped naming it as a provider and, for the days that have a file, the places of valley that involve it (the daily files of the last 60 days are kept). The state is the one at the end of each day.

## ASPA quality

![The ASPA quality section: errors, warnings and notes](uploads/8d0a30db0934fc7c1b793937aacef80a/quality-dark.jpg)

The **ASPA quality** section runs checks on every ASPA listed on the page and shows how many ASPAs have an **error** (something that cannot be right), a **warning** (very likely worth fixing) or a **note** (worth a look). Each group opens into the list of ASPAs, with a short explanation of why it matters.

| Check | Level | Meaning |
|---|---|---|
| AS0 together with other providers | error | `AS0` means *no transit provider*; listed next to real providers the ASPA contradicts itself, and the profile forbids it. |
| An AS listed as its own provider, or a private or reserved provider AS number | error | The entry has no meaning: an AS cannot be its own provider, and the profile forbids it; no real path goes through a private, documentation or reserved AS number. |
| Two ASes that list each other as provider | warning | A customer-to-provider link has a direction. When both list each other (siblings may do it on purpose) a path can climb and descend over that link, which weakens the detection of route leaks. |
| A provider not seen in BGP | warning | The RIPE RIS collectors see no route through that AS: a typo, a retired AS, or an AS that announces nothing. |
| An ASPA that expires within 30 days | warning | When the signed object expires the ASPA disappears, and the hops from the AS can no longer be checked until a new one is published. |
| A customer not seen in BGP, or a provider set of 30 or more ASes | note | An AS the collectors do not see may announce only where they do not look; with a very large provider set almost any path through the AS is accepted. |

The checks that need to know which ASes appear in BGP use a list refreshed every day (`visibility.json`, from the RIPEstat call *ris-asns*) and are left out when it cannot be loaded. A finding is a reason to look, not a verdict: a mutual pair may be intentional, and an AS can be absent from the collectors for good reasons.

In the **Routes seen in BGP** tab, the table of the **neighbours** of the origin compares the ASPA with the routes (see above). A neighbour that is a peer or a customer is not meant to be in an ASPA, so *not listed* is a gap only for a neighbour that is a provider; the invalid routes through not-listed neighbours are the ones to look at first.

## Statistics

![The Adoption page: the largest transit networks without an ASPA](uploads/3bae9430a6756b0bf8de487ac27e8999/adoption-dark.jpg)

The Adoption page (<https://aspa.ping6.it/statistics.html>) first has the chart of the ASPAs, **ASPAs over time** (daily since October 2023; stacked by RIR, or the total, the provider ASes, the median providers per ASPA, the no-provider ASPAs or the coverage, over the whole history, the last 12 months or the last 90 days, with a logarithmic scale and a download of the daily data as CSV or JSON); **ASPAs by RIR**, **providers per ASPA** and the **most-named providers** are under *Go deeper*. Then it answers who has an ASPA and who has not. The base is the set of networks (ASes) that the RIPE RIS collectors see in BGP; *coverage* is the share of them with a valid ASPA. It is shown:

- **by size of the network**, from the *customer cone*: the networks that one reaches through its customers, counting those of its customers' customers and so on, taken from the [CAIDA AS Relationships dataset](https://www.caida.org/catalog/datasets/as-relationships/). A network with no customers is a *stub*. The cone is inferred from observed routes, so it is an estimate and tends to be generous for large networks;
- **by RIR**, the registry where the AS number was registered (from the delegation files of the five RIRs), which is not always the trust anchor that holds the ASPA;
- **by country**, the country recorded in those files: where the number was registered, not necessarily where the network operates. Only countries with a minimum number of networks are listed by default, because a percentage of a handful of networks says little;
- **the 100 largest networks** by cone, each with its ASPA state, and a switch to show only those without one.

**Networks with an ASPA over time.** A chart of how many networks have an ASPA, month by month since the first one, for all of them, for each RIR or for a country (where the AS number was registered; an ASPA of a network that is not seen in BGP counts as unknown). The numbers are replayed from the events of the history and rebuilt once a day (`/api/v1/trends.json`). Under the chart is the HTML to show the same chart on another page: `/embed.html?country=IT` or `/embed.html?rir=ripe` in an iframe. The menu lists every RIR, AFRINIC included; the line of a RIR with no ASPA yet runs along zero.

![Networks with an ASPA over time for Italy, with the HTML to embed the chart in another page](uploads/8abaeb17cbf6fd24e0d2df4918a74b42/trends-dark.jpg)

![The Right now page: one number for each of its four parts above the tabs, and the share of invalid announcements by hour with the value of the hour under the pointer](uploads/d95df0f8a53af6326a00b86ac0af6845/now-dark.jpg)

The [Right now page](https://aspa.ping6.it/now.html) has four tabs. Above them there is one number for each part (the share of invalid announcements, the places of valley, how many ASPAs are the same in all the validators, how many RTR caches are connected), and pressing one opens its tab. On its line charts the pointer marks the nearest hour, and a small box says its value and its time.

![Valleys today](uploads/7eb96de92a0d22399ad1c522118f8438/leaks-dark.jpg)

Under the title of the page, two small lines give the numbers of the project: how many networks have an ASPA and how many changes to ASPAs have been recorded since 12 October 2023; and, for the routes of today, how many were checked and from how many collectors and feeder networks, the shares of valid, unknown and invalid ones, the places of valley and the routes checked in all the days of the history. A *feeder* is a network that sends its routes to a collector; one that feeds several collectors counts once.

**Valleys today.** Every route of 33 collectors (nineteen of RIPE RIS: rrc00, 01, 03, 04, 05, 06, 07, 10, 11, 12, 13, 14, 15, 16, 19, 20, 21, 23 and 25; fourteen of RouteViews, the other large collection project, with other peers: Oregon, route-views3 and 4, London, Palo Alto, Tokyo, New York, Perth, Atlanta, Singapore, Johannesburg, São Paulo, Sydney and Equinix; several hundred million routes in the table dumps, read once a day) is checked with the downstream ASPA verification. Places of valley are grouped by the two ASes it lies between, and told apart: a *valley through a peer or a customer* when the first AS after the climb is a peer or a customer of the one before it (CAIDA relationships; the route may have been passed on when it should not have been, or an ASPA or a relationship may be missing), a *gap in an ASPA* when it is a provider, which most likely means an ASPA that forgets a real provider. Available as `/api/v1/leaks.json`.

![Validators compared](uploads/6a45ee4b048b037ace89f4588d50c0f6/validators-dark.jpg)

**Places of valley over time** is the chart of the places of valley through a peer or a customer and of the gaps in ASPAs, one point a day (`/api/v1/leaks-history.json`). It is one point a day since 17 October 2026; the days from 1 September 2026 were rebuilt afterwards from the table dumps of 00:00 UTC of each day, with the ASPAs as they were at the start of that day (the last state of the day before, replayed from the history of changes) and the relationships dataset of its month, and a day that could not be rebuilt is missing. A change can come from the routes, from the ASPAs published that day or from the relationships dataset.

![Collectors compared: the places of valley that each collector sees](uploads/0fa33669accb7f71d1b6b632b431fdf4/collectors-dark.jpg)

**Collectors compared** has one bar for each of the 33 collectors, coloured by project (RIPE RIS or RouteViews), for the figure chosen in the menu: the places of valley it sees, the places that only that collector sees, its invalid routes as a share of the routes it reads, its feeder networks, or the routes it reads. A collector that sees many places alone has peers that the others do not have. **RIS and RouteViews on the same places** tells the same places apart by who sees them (only RIS, both, only RouteViews), for all the places, for the valleys through a peer or a customer, for the gaps in ASPAs and for the places seen by three feeders or more. A place that only one project sees is not wrong: it can come from a peer that the other does not have, or from a leak that lasts a few hours, because the tables are taken at different times.

**Validators compared.** The ASPAs of the two validators of this site, Routinator and Fort, of a second Routinator run by another operator (the one that AS59715 runs for its own routers, shown with its release next to ours), of rpki-client (the console of the project) and of the rpki-client that Cloudflare runs, side by side: how many customers have the same providers in all of them, and the ones that differ, with the providers each validator has. Rebuilt every hour, as `/api/v1/validators.json`.

**The validator as a router sees it.** A router does not read the JSON export of a validator: it keeps an RTR session with it and receives the records as they change. Below the comparison of the validators, this section shows that session for the Routinator of the site, kept by an independent RTR client ([RAVEN](https://github.com/nokia/bgp-routing-security-monitor), the open-source BGP routing security monitor of Nokia, in its `rtr monitor` mode) over RTR version 2, which carries the ASPAs as well as the VRPs. The tiles say whether the session is up, when the last sync was and what it brought, how many VRPs and ASPAs the client holds (the count of ASPAs next to the one of the JSON export that the rest of the site uses: they should agree within a refresh of the cache), the syncs of the last 24 hours and the anomalies of the last seven days. Two charts show the records held and the records announced or withdrawn hour by hour for 30 days, for ASPAs or VRPs. The detector of the client compares each measure of a sync (its duration, the time since the one before, the records announced and withdrawn) with the median and the deviation of the previous syncs: a sync far off is an anomaly, high or medium, listed with its values; it says nothing before it has seen 100 syncs. A validator that stops publishing, loses objects or floods its routers shows up here before any route changes. A table puts **the caches side by side**: besides the validator of the site, a second validator of the site with different code (Fort, on the same host as Routinator: when the two disagree the fault is in the code of one of them, when both differ from the references it is in the network or the timing) and reference caches run by somebody else and followed by their own monitors, the Routinator of AS59715 (another release of the same validator, on another network) and the public RTR servers of Level66 Network and of DaKnObNET in Zurich (all three RTR version 2, with the ASPAs), and of DaKnObNET in Amsterdam (rpki-client with StayRTR) and of Cloudflare (on its rpki-client validator), which speak RTR version 0, so they carry no ASPA and check the VRPs only. A change that every cache sees comes from upstream, a registry or a repository; one that a single cache sees is that validator's own. The anomalies of every cache are listed with the cache they belong to, and the messages to whoever runs the site say on which cache an anomaly was found. The session events (connections, resets, errors) of the cache of the site close the section; the hourly refusal of RTR version 2 by a reference cache is shown there as a version probe, not as an anomaly. The same data is `/api/v1/rtr.json`; the status page checks the session, and whoever runs the site is told of every anomaly that could hurt a router: a fault of the session, or a sync out of the usual upwards and by more than a fault needs (half an hour between syncs, a sync of 10 s, a thousand VRPs or twenty ASPAs changed at once). A late sync that brought nothing is not told (a cache with nothing new is asked again when its refresh interval ends), and a serial that stands still for three hours is told once on its own. The monitor also checks each delta against the records it holds: a VRP announced again while held, or a record withdrawn while not held, is against the protocol (errors 7 and 6 of RFC 8210, for which a router drops the session), and a router that ignores the repeated announcement and applies the withdrawal that follows loses a valid VRP. The monitor keeps the record, writes a high anomaly of the session (*records against the protocol*, with how many) and asks the cache for everything again on the same session; the records announced again are left out of the counts of the VRPs changed, on the page and in the alerts, since they changed nothing. A cache with a known fault can have an anomaly left out of the alerts, and the note under its name in the table says so; the anomaly stays in the table of the anomalies. No cache has one left out today. Until 14 November 2026 it was so for the records against the protocol of Fort, whose deltas repeated records that did not change ([FORT-validator #204](https://github.com/NICMx/FORT-validator/issues/204)): the Fort of this site now runs with the correction proposed in [FORT-validator #205](https://github.com/NICMx/FORT-validator/pull/205), and its deltas have been exact since. The idea comes from the RIPE Labs article *Your router trusts its validator. But who's watching the validator?* (Ritesh Mukherjee, November 2026).

The numbers are rebuilt once a day and available as JSON at `/api/v1/adoption.json`. ASPAs of networks that the collectors do not see are not counted.

**Incidents and ASPA.** The [Incidents](https://aspa.ping6.it/incidents.html) page puts the ASPAs next to the routing incidents that the detectors of the research project find (`data_scripts`: `stream.py` listens to the updates of a RIPE RIS collector, `incident.py` groups them into incidents). An incident is a *candidate*, not a verdict, and no AS number of a detected incident is published. The detectors look for a valley in the path (the relationships of CAIDA, told apart as an upward leak, a lateral leak and a full propagation), an origin that no ROA authorises, a more specific with another origin, flapping, a mass withdrawal, a link of the path that CAIDA does not know and that was not in the table of the collector at the start of the day (a candidate of forged origin or path shortening), an AS that comes back in the path after another one, a private AS number in the path, and what the registries do not list: space and AS numbers that no RIR has allocated. They also count the more specifics of one origin (an excessive deaggregation, a flood), a prefix that does not settle, an origin with a burst of updates, and a session that ends with an update error. An AS that is in a valley in twelve hours of the day or more is a *persistent valley*, more likely a relationship that CAIDA gets wrong than a leak: it is a line of the table and is left out of the chart.

For each incident the AS paths that it kept are checked with the downstream procedure, in three ways: with the **ASPAs of the day** the incident began, as they were at its start (the last state of the day before, replayed from the history of changes); with **complete ASPAs**, where every network publishes the providers that CAIDA infers for it (the best case, and for a valley it agrees by construction); and with a part of the networks publishing those complete ASPAs, from none to all, *at random* or *the largest first*. The table gives the verdicts by type, with the types of the survey that a detector tells apart under their class, and the chart the share of the incidents that would be Invalid for each share of the networks that publish. The time frame is the one under the title (the updates of the collector between two times, in UTC); the last 30 days are one of the periods you can choose.

The page covers the time since the first ASPA, 12 October 2023. The recorder of the site listens since 4 October 2026; the days before are read again from the archive of RIPE RIS (the update files of the same collector), with the relationships, the ROAs and the delegations of each day, and appear as they are done. The chart *Day by day* has a bar for each day read so far (the incidents, the share that is Invalid or Unknown with the ASPAs of the day, or one type); with the pointer on it you read the numbers of a day, and a click chooses the file with every incident of that day, to download. *Period* applies to the numbers at the top, to the table and to the chart of adoption: everything, a year, or the last 30 days. Everything and the years add up the days, each judged on its own (a network is a persistent valley when its leaks begin in 12 hours of one day); the last 30 days are read as one window, so their lines FP, PV, UL and LL are not the sum of the days. An incident belongs to the day it ended. The archive is read a month at a time, each month from an empty state: an incident still open at the end of a month is written then, and may be found again in the next.

The types are those of the taxonomy of our survey of Internet routing security (Servillo et al., *IEEE Communications Surveys & Tutorials*, vol. 28, 2026, Sec. III, doi:10.1109/COMST.2026.3714569): route manipulation (PRH, ASM), routing consistency (VOL, DEG), policy violation (RLK, POL) and session-based (ATR). The page explains them in full, each code in the table has a tooltip with what it stands for and what the detectors look for (on hover, on keyboard focus or with a tap), and a table says which of the 27 types the detectors observe and why the others are not. An ASPA judges the AS path: a wrong origin, flapping and mass withdrawals have little or no path and are not expected to be Invalid. The same numbers are in [JSON](https://aspa.ping6.it/api/v1/incidents.json). Every day is in [incidents-history.json](https://aspa.ping6.it/api/v1/incidents-history.json), and every incident of a day in `/api/v1/incidents/rrc00/YYYY-MM-DD.jsonl.gz`.

![The Incidents page: the tiles and the table of verdicts by type of incident, with the types of the survey under each class](uploads/6925dbf03d44b451d78900be94eec7bc/incidents-dark.jpg)

![If more networks published an ASPA: the share of the incidents that would be Invalid against the share of the networks that publish, the networks with the most customers first or in random order](uploads/51b22b84ea438641746dda99d29f71dd/incidents-chart-dark.jpg)

**From allocation to ASPA.** For each RIR, region and economy: the AS numbers allocated, advertised in BGP and with an ASPA, with the share each step keeps, and the figures per million Internet users (World Bank data); by year of allocation and width of the number; and the ASPAs that name AS numbers that no registry has allocated. File: `/api/v1/resources.json`.

**Valid routes by address space, and IPv6 and IPv4 side by side.** The routes of the 33 collectors again, with two other ways of counting them. *Valid routes by address space and by length of the path* weighs each route by the addresses it covers (IPv6 in /48s) instead of counting it once, and tells the verdicts apart by the number of ASes in the path; the same space seen by several collectors counts each time. *IPv6 and IPv4 side by side* puts the two families in one table with the ratio IPv6 / IPv4: routes, origin ASes, shares of valid, unknown and invalid routes, the valid share of the address space, and the average length of the AS path, also weighted by address space. Most routes are unknown because most networks have no ASPA yet; only a route whose every hop is covered by an ASPA is valid.

![Valid routes by address space and by length of the AS path, with a bar of the three verdicts for each length](uploads/3999c527cf1b033b998d6357b0afa9ab/coverage-dark.jpg)

**Invalid announcements, as they happen.** A sample of the RIPE RIS Live stream, checked with ASPA: the share of invalid announcements by hour for 14 days, the profile and the origins and prefixes with the most invalid announcements. File: `/api/v1/invalid.json`, updated every ten minutes.

## Writing your ASPA

![The examples page: a checker that reviews a list of providers](uploads/69e12d2920dc07755c9cdc7e03cb0e63/examples-light.jpg)

The examples page (<https://aspa.ping6.it/examples.html>) explains what to put in an ASPA (list every provider, backups included; list providers only, never peers or customers, and the route server of an exchange point only when it puts its own AS number in the paths) with six cases, the common mistakes and a checker: type your AS number and the providers you intend to list, and it points out contradictions (AS0 with other providers, an AS as its own provider, private numbers) and compares your list with the ASPA that is published now. The check runs in your browser; it also asks this site for the ASPA that is published now, and resting the pointer on an AS number asks RIPEstat for its name.

## Status

![The status page: each part of the service with its state](uploads/7a9d15040a5efe12b565b45ad3b61f17/status-light.jpg)

The status page (<https://aspa.ping6.it/status.html>, the last item of the menu at the top) shows when each part was last updated: the validator, the per-AS files of the API, the daily history, the BGP visibility file used by the quality checks, the adoption numbers, the valleys of the day (table dumps), the comparison of the validators, the RTR session with the validator and the notification service. A part is *late* when it is older than expected and *down* when it is much older or does not answer. When the validator of the site fails or does not answer within five seconds, the ASPAs, the status and the validity of the routes are answered by a second Routinator, the one that AS59715 runs for its own routers: the pages go on with fresh data, and the check of the validator is *late* with a note that says who answered. The second validator is asked only then. The page checks from your browser, so it shows what you would get, and refreshes every minute. The same checks give the **dot next to Status in the menu** of every page: green when all the checks are green, red when all are red, orange otherwise (a late check counts as not green).

**Over time.** Under the table the chart shows the state of each part in the last 24 hours, 7, 30 or 90 days: one strip for each part, and each cell has the worst state in its stretch of time (green OK, orange late, red down, grey no sample). Next to a strip is the share of the checks that found the part OK; hover over a strip, or focus it and use the left and right arrows, to read a cell. Below are the last problems and a table with the same figures. A job on the server runs the same checks every 15 minutes and keeps the results (see *Deployment*, the status history); the page reads them from `/api/v1/status-history.json`.

```mermaid
sequenceDiagram
    autonumber
    participant C as :cron (every 15 minutes)
    participant J as :build-status
    participant N as aspa.ping6.it :nginx
    participant F as :status-history.json
    actor V as Visitor
    participant B as :Browser

    C->>J: run
    J->>+N: the checks of the status page (validator, API files, adoption, leaks, validators, RTR session, notifications)
    N-->>-J: how old each piece of data is
    J->>J: a letter for each part: o (OK), l (late), d (down), - (not checked)
    J->>F: add a sample, drop those older than 90 days

    V->>B: open the status page
    B->>+N: GET /api/v1/status-history.json
    N-->>-B: the samples
    B->>B: one strip for each part, the worst state in each stretch of time
```

**Availability by month** sums it up: for each month the share of the checks that found each part OK, kept for good (the chart above keeps 90 days), with the number of checks recorded and what share of a full month that is, so that a month with gaps is not mistaken for a perfect one. A period in which nothing was measured can be marked as such: its parts are then taken as OK, and the page says when. The numbers are in `/api/v1/status-months.json`. The messages about a part that becomes late or down go to whoever runs the site: there is no subscription to them.

![Availability by month of each part of the service](uploads/43c19a7ab900cbe7e86f55dd2d6d327a/status-months-light.jpg)

## Sharing, badges, feeds and the API

![Share and follow: page, feed and JSON of an AS, and the notification form](uploads/2b5ebb2fc611eb2e0d7a3fb7f5fc7fba/share-light.jpg)

Every AS has a page of its own, `https://aspa.ping6.it/as/AS8283`: it is the same page, already showing that AS, so it can be bookmarked or linked. Under each result, **Share and follow** has the links to that page, to an **Atom feed** of its changes (its own ASPA, and the ASPAs of others that add or drop it as a provider, so a provider can follow who starts to name it) and to the **JSON** of the AS, and **Add the badge to your site** gives a small image, with Markdown and HTML to paste, that shows the state of its ASPA and how many providers it lists.

The API page (<https://aspa.ping6.it/api.html>) describes the JSON, the badge, the feed and the subscriptions, and has the **download of the whole list** of ASPAs as CSV or JSON (for one RIR or all; also `/api/v1/aspas.csv` and `/api/v1/aspas.json`), and there is an OpenAPI description at <https://aspa.ping6.it/api/openapi.json>. Two things that the pages compute can be asked to the API too: the check of an AS path (`/api/v1/verify?path=3356+1299+680`, with `direction=downstream` for a route that comes from a provider), which answers with the verdict, what the ASPAs say about each hop and the ASes without an ASPA; and every finding of the quality checks, in `/api/v1/quality.json`. The per-AS files are rebuilt every 15 minutes from the same data as the page, so a change can take up to half an hour to appear there.

## Notifications by e-mail and webhook

**Get notified by e-mail or webhook** subscribes you to one AS. You receive a message when its own ASPA appears, changes or disappears, and when another ASPA adds or drops it as a provider (the same events as its feed). The validator is checked every ten minutes, and a change is announced only when two checks in a row show it, so that a repository that is unreachable for a moment does not cause a false alarm.

As an extra, a box under the form asks for the **places of valley** that involve the AS: once a day, when a new one appears (the AS inside a valley, or its ASPA that seems to miss a provider), you get one message each. The places that exist when you subscribe are not announced, only the new ones. The box is chosen when you subscribe; to change it, stop and subscribe again. A webhook receives them as `aspa.leak`.

A second extra, *Also tell me when AS… is the origin of N invalid announcements in ten minutes*, watches the routes as they happen: every ten minutes the server listens to the stream of RIPE RIS Live, from all its collectors, for about nine minutes, checks each announcement with the ASPAs (the same downstream procedure as the rest of the site) and counts, for each origin AS, the ones that are invalid. When the AS of your subscription reaches the threshold you chose (5, 10, 50, 100, 500 or 1000), you get one message with the count, its share and the prefixes with most, and then no other for six hours, however long it lasts. The first message comes within about twenty minutes of the start of the problem: the stream is read in runs of ten minutes, and the service looks at the result of each run every ten minutes. A webhook receives it as `aspa.invalid`. Like the places of valley, it is a lead: an invalid announcement is a valley in the path, which is a leak, a forged path, or an ASPA that misses a provider.

The **state of the service** is not something to subscribe to: the Status page and the dot in the menu show it to everybody, as the *RTR caches* tab shows the anomalies of the RTR sessions. The messages about them (a part that becomes late or down, a sync out of the ordinary) go to whoever runs the site.

- **E-mail.** Type your address. A message with a link comes to it; nothing is sent until you open the link and press the button. Every notification has a link to stop, and a `List-Unsubscribe` header that mail programs show as an unsubscribe button. The messages come from `notifications@aspa.ping6.it`, are signed with DKIM and are plain text. If they land in the spam folder, mark them as not spam.
- **Webhook.** Give an `https` address with a public host name (port 443 or 8443; not an IP address, not a private network). The service first sends a `verification` request with a random challenge in the `X-ASPA-Challenge` header, and the address must answer with a 2xx status and `{"challenge": "…"}` with that value; only then the subscription is active, and the **secret** is shown once. Each delivery is a JSON `POST` signed in the `X-ASPA-Signature` header (HMAC-SHA256 of the timestamp, a dot and the body, with the secret); the format is on the API page.
- **Failed deliveries.** A message that cannot be delivered is kept and tried again after 10 minutes, 30 minutes, 1 hour and 2 hours; the messages of one subscription go in order. A subscription, e-mail or webhook, that fails five attempts in a row is switched off (asking for it again and confirming starts it again), and a message that is more than two days old is dropped.
- **What is kept.** The address (or the webhook address and its secret), the AS and the dates of subscription and of the last notification, for as long as the subscription lasts, and the notifications that are waiting to be delivered (at most two days). A request that is never confirmed is deleted after two days, and a subscription that was switched off after failed deliveries after thirty. The service does not store visitor addresses: it only counts them in memory to limit abuse, a few requests an hour. The web server, like any, writes the address of each request, with the time and the page asked, in its access log; the logs are compressed every day, kept 365 days and then deleted, and are used only to run and protect the service. Nothing is used for anything else or given to anyone; stopping deletes the record. The privacy information of the University of Padova is at <https://www.unipd.it/en/privacy>.

This is a research service run without guarantees: a notification may be late or, if a mail server rejects the message, lost.

## Links and keyboard use
Every AS has a page of its own, `https://aspa.ping6.it/as/AS680` (`https://aspa.ping6.it/#AS680` works as well). The routes of a prefix or an AS have an address, `https://aspa.ping6.it/#routes=AS3333`, and so has an AS path check, such as `https://aspa.ping6.it/#path=3356+680&from=up` (`from=up` for a route received from a customer or a peer, `from=down` for one received from a provider). Any of them can be bookmarked or shared.

Everything can be used from the keyboard: the lookup field, the tabs (with the arrow keys, <kbd>Home</kbd> and <kbd>End</kbd>), chips, chart bars and the buttons are all reachable with <kbd>Tab</kbd>, and the tooltips follow the focus. The page follows your system's light or dark setting and adapts to narrow screens.

**Back to the top.** On a long page, once you have scrolled down a screen, a round button with an up arrow appears at the bottom right. It takes you back to the top and puts the keyboard focus there.

**A quick look at any AS.** On the Look up page and the Adoption page, a click on an AS number opens a small window with what the site knows about it: whether it publishes an ASPA and with which providers, how many ASPAs name it, whether the route collectors see it, the findings on its ASPA and its last change. Escape closes it; a click with <kbd>Ctrl</kbd>, <kbd>Cmd</kbd> or <kbd>Shift</kbd> goes straight to the page of the AS. The window asks this site for one small file (`/api/v1/as/<number>`) and nothing else.

**The name of an AS.** Rest the pointer on an AS number, or reach it with the keyboard, and its name in the registry of its RIR shows as a tooltip. The name comes from RIPEstat: the page asks for it only for the ASes you look at, once in a visit, and this sends the AS number to RIPEstat. Thanks to Leo Vegoda of PeeringDB for suggesting it.

## Where the data comes from
The data comes from [Routinator](https://github.com/NLnetLabs/routinator), the RPKI validator run at [rpki.ping6.it](https://rpki.ping6.it/). It validates the RPKI repositories of all five RIRs and the page reads three of its outputs:

- the list of valid ASPAs ([jsonext](https://rpki.ping6.it/jsonext?exclude=routeOrigins,routerKeys), route origins and router keys left out), and
- the validator status, which supplies the last validation time and the Routinator version, and
- the origin validation of a route (prefix and origin), when you check the routes seen in BGP.

The chart of ASPAs over time, the changes and the quality checks read three more files, `history.json`, `events.json` and `visibility.json`, from `/api/v1/archive/`, a copy (made every ten minutes) of the `history` branch of the project, where a daily job adds one row and an hourly one the day's changes. The Atom feed of the changes, `/changes.atom`, comes from the same branch and is kept for ten minutes. The routes seen in BGP come from RIPEstat, in your browser, when you ask for them. The Incidents page is built once a day from the updates of one RIPE RIS collector (RIS Live) that a service on this host records.

Most numbers behind the Adoption page and the country of each AS are built once a day from public datasets: the delegation files of the five RIRs (the country and the registry of each AS number), the [CAIDA AS Relationships dataset](https://www.caida.org/catalog/datasets/as-relationships/) (the size of a network, the Tier-1 list and the exchange-point ASes), the list of the ASes that the RIPE RIS collectors see, the table dumps of 33 collectors of RIPE RIS and RouteViews, and the World Bank open data. The invalid announcements come from RIS Live every ten minutes, and the validators are compared every hour. The JSON, the badge and the feed of each AS are built every 15 minutes from the validator's list and the history files.

The validator starts a new run ten minutes after the last one ends, a run takes a few minutes, and the web server keeps its answer for 2 minutes, so a new ASPA can take a little while to show up here. The *last validation* time in the header tells you how fresh the data is.

## Reading the results
- **No ASPA is not an error.** Many ASes have not published one yet. It only means the page has nothing to show for them.
- The page shows what **this validator** sees. Another validator, or the same one a few minutes later, may differ slightly.
- An ASPA lists providers for one customer. It says nothing about peers, and it does not check any specific BGP route: that is done by routers that use these objects.
- Validity dates are those in the signed object. An expired ASPA is not shown, because the validator discards it.
- **A valley is not always a leak.** An ASPA that does not list one of its real providers makes valid routes look like valleys; press *why?* on the place, and read the table of valleys together with the neighbours of the origin and what the registry says about them.
- **Evidence and the measurement of the tromboning are readings, not verdicts.** They come from the routes that the collectors see now (a table dump up to eight hours old). No evidence is not proof of a peer, and the country where an AS is registered is not where it works.

## If something does not load
If the page shows *Could not load the ASPA data*, neither the validator of the site nor the second one answered, and no earlier copy was at hand. Wait a minute and reload. If it persists, the error text in the message shows which request failed. If a number or a table looks old, open the [status page](https://aspa.ping6.it/status.html) (the last item of the menu, with a dot): it says which piece is late.

## The footer
The first row shows the **release** you are using, the **commit** it was built from (`sha@YYYYMMDDhhmmss`, Italian time), a link to contribute on GitHub, a link to the [accessibility](Accessibility) statement and the address your request came from as the server sees it, which links to RIPEstat (nothing is sent there unless you follow the link). The second row credits the Department of Information Engineering (DEI), University of Padova, FreeBSD, the validator (Routinator) and the editor the page was written in, and ends with a heart. The **menu** at the top has Home, Statistics, Incidents, Examples, API, Guide and Status, with a dot that says whether the checks of the status page are green (all green), orange (some are not) or red (all red).

## Contributing

The code is on GitHub, <https://github.com/Antonio-Prado/aspa-explorer>: open an issue to report a problem or suggest something, or fork it and send a pull request. The GitHub copy is made from the private repository where the project is developed, so a pull request is read there and applied by hand, keeping you as the author; [CONTRIBUTING.md](https://github.com/Antonio-Prado/aspa-explorer/blob/main/CONTRIBUTING.md) says how. For a security problem write instead to the address in [SECURITY.md](https://github.com/Antonio-Prado/aspa-explorer/blob/main/SECURITY.md).

