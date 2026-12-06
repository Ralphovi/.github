# Digital household

> **IT should make everyones life better, not only companies' balance sheets.**

This org is the code behind **[Haushalt digital](https://haushaltdigital.de)**
(in English: [Digital household](https://digitalhousehold.eu)), a blog about digitising
and automating a household with self-hosted tools: paperwork, finances, school and
everyday life. The blog explains each setup so you can rebuild it. The code to rebuild it
is here.

Every part has to meet four rules:

1. **It makes life better.** Each tool has to save time, money or worry. It isn't an
   end in itself.
2. **It's cheap to run.** Every euro has to earn its keep.
3. **It doesn't lock you in.** No subscription you can't cancel without everything
   falling apart, and no handing your life over to a company to run it. Data stays in
   open formats, such as OFX for statements and plain-text ledgers for bookkeeping, so
   you can read it without our tools.
4. **It's secure.** Your data stays at home, it isn't shared with the next company,
   and it's protected against attackers.

Automation proposes and you decide: nothing is booked, filed or changed without your OK.

## Money

Bank and broker statements go in, and a ledger you own comes out:

```
statement PDF / CSV  →  ofxstatement plugin  →  OFX  →  autobook  →  Beancount ledger
                                                                  ↘  depotbuch (portfolio)
```

| Project | What it does |
| --- | --- |
| [**autobook**](https://github.com/Ralphovi/autobook) | Books OFX bank statements into a [Beancount](https://beancount.github.io/) ledger. It proposes an account for every line and you approve them in a plain-text review file. |
| [**depotbuch**](https://github.com/Ralphovi/depotbuch) | A self-hosted portfolio tracker across all brokers and deposits, net of taxes. |
| **ofxstatement plugins** | Convert statements from banks to OFX: [Revolut](https://github.com/Ralphovi/ofxstatement-revolut), [Scalable Capital](https://github.com/Ralphovi/ofxstatement-scalable), [Consorsbank](https://github.com/Ralphovi/ofxstatement-consorsbank), [Sparkasse loans](https://github.com/Ralphovi/ofxstatement-sparkasse), [easybank](https://github.com/Ralphovi/ofxstatement-easybank), [American Express](https://github.com/Ralphovi/ofxstatement-amex) and [PayPal](https://github.com/Ralphovi/ofxstatement-paypal-2). |
| [**ofxstatement-testbed**](https://github.com/Ralphovi/ofxstatement-testbed) | Runs every plugin's tests together against the [ofxstatement](https://github.com/kedder/ofxstatement) core. |

## Family history

| Project | What it does |
| --- | --- |
| [**gramps-testbed**](https://github.com/Ralphovi/gramps-testbed) | End-to-end interface tests for [Gramps](https://github.com/gramps-project/gramps), the open-source genealogy application, and its add-ons. |

## How we work

Contributions run through a deterministic **Plan · Do · Check · Act** quality cycle,
for example [autobook-pdca](https://github.com/Ralphovi/autobook-pdca). Models draft the
work, and a human signs off before anything is published or merged.

We build on open source and maintain forks where we need them:
[ofxstatement](https://github.com/Ralphovi/ofxstatement) (the core) and
[ofxstatement-paypal-2](https://github.com/Ralphovi/ofxstatement-paypal-2).

## Join in

Contributions are welcome under one shared
[contributing guide](https://github.com/Ralphovi/.github/blob/main/CONTRIBUTING.md):
open an issue first, then link it from your pull request.
