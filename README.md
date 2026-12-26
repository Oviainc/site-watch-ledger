# Site Watch Ledger

**A local-first website watch log for small teams: reports written in English, French and Spanish, an interface in 76 languages, no account, no subscription. We record each check by hand, and the ledger keeps the dated proof.**

**Live tool:** https://oviainc.github.io/site-watch-ledger/

![Workflow: record a check, dated proof log, weekly report out](assets/workflow.svg)

![Preview of the tool: dashboard with a certificate days-left figure and log lines](assets/preview.svg)

## What we built

We built this ledger for a simple job that still matters every week: knowing which websites were checked, when each check happened, what the check found, and which certificate is about to run out. Memory and scattered notes cannot answer those questions later. A dated log can.

Plainly stated: version 1 is a manual log. The tool fetches nothing, pings nothing, and watches nothing by itself. We visit each site, we record what we find, and the ledger keeps the record straight.

With this tool, we:

- Open on a **fictional demo business**, Verano Studio, whose three demo sites carry checks already recorded in English, French and Spanish under a plainly labelled banner, so the dated proof log, the certificate countdown and the weekly report already have something to work on; one click clears the demo permanently and starts empty
- Add a **site** once, with a name, a URL, and a **certificate expiry date** taken from the certificate itself
- Name a **renewal owner** for each site, the person who renews its certificate: the name sits in the sites table beside the expiry date, can be set or cleared from the list at any time, is counted on the dashboard, is split in a **By renewal owner** view, and travels into the weekly report, which also names the sites with no owner on record, so an expiring certificate always points at a person, never only at a date
- Read the watch back **by last check**: every site grouped by when it was last checked, checked in the last 7 days, last checked 8 to 30 days ago, or over 30 days ago or never checked, with a count and a share for each group, so a site drifting out of the weekly rhythm is a number at a glance, not a gap found later
- Read the watch back **by certificate expiry**: every site grouped by the expiry date on its record, expired, due within 30 days, due in more than 30 days, or no expiry date set, with a count and a share for each group, so the renewal window is a picture of the whole book, not a flag read site by site
- Read the watch back **by latest status**: every site grouped by the status of its most recent check, up, down, changed, or issue, or no check yet, with a count and a share for each group, so the sites that need attention first are a picture of the whole book, not a scan down the table
- Read the watch back **by site**: every site with the checks recorded for it, its share of all checks, and its latest check date and status, most checked first, so the sites that carry the checking rhythm, and the sites with no check at all, are a picture of the whole book, not a count down the log
- Record a **check** for a site in seconds: the date, a status chosen from up, down, changed, or issue, and a note, with change notes living in that note field
- See a **dashboard** for every site: the days left to certificate expiry, an expired flag once the date has passed, an expiring soon flag from 30 days out, and the latest recorded status with its date
- Keep a **dated proof log**: every check ever recorded, newest first, each one tied to its site, its date, its status, and its note
- Build a **weekly report** from the record only: sites watched, checks recorded in the last 7 days with their statuses, certificate expiries within 30 days named with their dates and their renewal owner where one is on record, sites with no check in the last 7 days named, and sites with no renewal owner named, so the gaps are visible instead of forgotten
- Write that report in **English, French, or Spanish**, in the language chosen on the language bar
- Export or import a **JSON backup** of everything, so the whole record moves between devices and stays recoverable

## Who we built it for

Small teams, studios, freelancers, and site owners who look after one website or several, and who want a plain answer, on paper, to what was checked this week and what needs attention next. The ledger suits anyone who checks sites by hand today and is tired of proving those checks from memory, chat threads, or loose notes.

## Languages, properly

The interface carries the full OVIA language set: a **76-language picker**, English as the source, the French and Spanish interface wording written by hand, and the other 73 languages running through the same translate flow as the OVIA site. The weekly report stays written in **English, French, or Spanish**, in the hand-set language chosen for it, not only the buttons and headings. The interface and the report wording in each of those three languages are written in that language, not passed through word-for-word machine translation.

## How the moat works

- **Your data accumulates here.** Every site added and every check recorded makes the next weekly report stronger. A dated history of checks is a record a blank notebook cannot match, because the history itself is the proof.
- **Language depth is the niche.** Watch logs and status tools often treat other languages as an afterthought. We wrote the full workflow and the report in English, French, and Spanish from the start, and the interface carries 76 languages.
- **The certificate countdown compounds.** Every site carries its own expiry date, so renewal pressure reads from the record itself, weeks ahead, instead of arriving as a surprise on the day a certificate lapses.
- **The owner is part of the record too.** A date with no name attached is a warning nobody owns. The renewal owner sits on the same record as the expiry date, so the countdown points at a person, and the sites still missing one stay visible in the view and the report until every certificate has a name.
- **Staleness is part of the record too.** A site nobody has looked at in a month is a gap the record should name itself. The By last check view groups every site by the age of its last check, so the weekly rhythm reads its own misses before they become an expired certificate or a broken page.
- **Expiry is read back, not remembered.** A certificate date sitting in a table is easy to skim past. The By certificate expiry view groups every site by how close its date is, expired, due inside the 30 day renewal window, due later, or carrying no date at all, so what needs renewing first is read from the record at a glance.
- **Status is read back, not scanned for.** A down or issue flag sitting in a table row is easy to miss when the book grows. The By latest status view groups every site by what its latest check found, so what needs fixing first is read from the record at a glance, and a site with no check at all stands in its own group instead of looking fine.
- **Coverage is read back, not assumed.** A total check count says nothing about where the checks landed. The Checks by site view reads every check back to the site it belongs to, so a site checked every week and a site never checked stand side by side in the record, and the weekly rhythm is judged site by site, not by its total.
- **The gaps compound too.** The weekly report names the sites with no check in the last 7 days. A routine that names its own gaps gets harder to drift away from, week after week.
- **It embeds in the weekly workflow.** Checking sites and reporting on those checks are not one-off tasks; they are a rhythm. A tool that sits in that rhythm stays.
- **Clients see it.** A weekly report built from a dated log reads differently from a verbal assurance. The proof travels, and the tool is discovered through the reports themselves.

## Local-first and private

There is no account and no server. Everything is stored only in the browser local storage on the device where the tool is used. Nothing is sent anywhere. The tool makes no requests to the sites on the list: recording a check never contacts the site named. Export a backup regularly, and import it on another device whenever needed.

## Use it

Open the tool, add each site once with its certificate expiry date and the name of the person who renews it, record a check each time a site is looked at, and build the weekly report at the end of the week. No sign-up step stands in the way.

## The managed version: Prove It on Paper

Site Watch Ledger is the free front door to **Prove It on Paper**, the OVIA system for records that stand up as proof: dated logs, clear reports, and evidence kept in order. In the free tool, the checking stays in our hands, by design. In the managed version, the watching itself is done for the client: checks carried out on a set rhythm, findings recorded on the same kind of dated log, certificate dates watched ahead of expiry, and a weekly report delivered from the record. The free tool stays free either way; the managed version is there when the routine is better handed over, and the record built here shows exactly what that routine looks like.

## Licence

MIT, see `LICENSE`.
