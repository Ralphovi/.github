# Ralphovi

> **Your household's data belongs on your own machines.**

A household keeps important records: bank statements, investments, loans, and family
history. Banks, brokers and apps lock those records into formats and services you don't
control. Ralphovi builds tools to get them out and keep them yourself.

Three rules guide the projects:

1. **Self-hosted.** Everything runs on your own hardware. No account to create, no
   service in the path, nothing that stops working when a vendor changes its mind.
2. **Open formats.** Data goes into formats you can read without our tools: OFX for
   statements, plain-text ledgers for bookkeeping. They will still be readable long
   after the software that wrote them is gone.
3. **You decide.** Automation proposes and you approve. Nothing is booked, filed or
   changed without your OK.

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
