# Financing Finder

**The digital front door to development finance, for DBJ first and for the Caribbean next.**

A small business owner answers nine quick questions on her phone. In return she gets:

- **the programme that fits her best**, and why
- **where to go**, including whether her own bank already offers it
- **how a lender will see her**: a readiness score with a plain-language fix for each gap
- **the documents to bring**
- a summary she can **send by WhatsApp** or hand to her bank as structured data (JSON)

Built in one day at the Claude Community Caribbean Impact Lab with the Development Bank of Jamaica (DBJ), Kingston, December 2026.

## Who it's for

The baker in St. Elizabeth whose roof and oven were taken by Hurricane Melissa. There is a recovery programme built for exactly her, offered through her own bank, and she has never heard of it. The Financing Finder is the moment she finds the door.

## How it works

- **One page, no server, no sign-up.** Everything runs in the phone's browser, and nothing the user types leaves the phone unless she shares it.
- **Four languages:** English, French, Kreyòl and Spanish.
- **Phone-first**, and light enough to load on a weak signal after a storm.
- **Rules as settings, not code.** Programmes, routing rules, partner lenders and readiness checks all live in one data block (`DATA` in `index.html`). The same data can be edited live in the page under **Programme data (rules as settings)**.
- **Open data.** "Copy as data (JSON)" exports the answers, the match, the readiness gaps and the document list in a simple format (`financing-finder/1.1`) that any partner bank can read.

## Run it

Open `index.html` in any modern browser. That's it.

## Adapt it for another country

Every island has the same shape: a development bank, partner lenders, and small businesses the banks call too risky. To use the Finder somewhere else, change the data, not the code:

1. **`programmes`**: each programme's name, type (loan, grant, support, guarantee), where to apply, and a description in each language.
2. **`rules`**: checked from top to bottom; the first rule whose conditions match the answers gives the best fit and a backup.
3. **`lenders`**: each partner bank or credit union and the programmes it offers. This powers "Good news: your own bank offers this."
4. **`readiness`**: the checks a credit officer makes. Each one fails when the answers match its `failWhen` conditions.

Paste the new data into the settings box to test it, then save it into `index.html`.

## Data and disclaimer

Programme details were gathered from public sources (DBJ, the Ministry of Industry, Investment and Commerce, JIS and Jamaican news reports) as of December 2026. Programmes change, so always confirm with the institution.

This is a prototype, not an official DBJ service.

## Licence

MIT. Free for every institution in the region to use, change and share.
