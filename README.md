# DLPR

**Data · Logic · Presentation · Routing**

DLPR is a way to organize a program so that every piece of code has one obvious home. It works in
any language that can split code into files and functions, for web applications, command-line tools
and scheduled jobs.

It is for one developer, or a team of two to four, who want clean separation without the overhead
of an enterprise framework.

This repository is documentation. There is no code here to install.

## The idea

Most frameworks organize code by technical role. DLPR organizes it by the question it answers.

| Layer | Question |
|---|---|
| **Data** | WHERE does data come from or go? |
| **Logic** | WHAT do we do with the data? |
| **Presentation** | HOW do we deliver results? |
| **Routing** | WHY is this code running? |

Every request enters through Routing, and calls only go down:

```
Routing  →  Logic  →  Presentation  →  Data
```

A layer may call any layer below it, and none ever calls up. Two rules narrow that:

- Routing asks Logic for what it needs. It never goes to Data, except to read configuration.
- Presentation is handed everything it shows. It never fetches.

## The test

**If you can't say which layer a piece of code belongs in, the code is doing too much.** Split it,
and ask again.

## What DLPR insists on

- Business rules live in Logic, and nowhere else.
- An entry point makes one service call for each action.
- Every output, whether a page, an email or a file, leaves through Data.
- Code is handed what it needs. Nothing is looked up, scanned for or built out of sight.
- Expected failures are returned, with the cause and the fix. Only surprises are raised.
- Two levels of folders, not three.
- A test enforces the layer rules, because people forget.

## What it leaves to you

The language, the database, the template engine, the shape of your route table, whether you use
classes, and your language's own naming style.

## Read next

| You want to | Read |
|---|---|
| Understand the layers and their rules | [The four layers](docs/layers.md) |
| Decide where a piece of code belongs | [Where does this code go?](docs/placing-code.md) |
| Lay out a project | [Folders and names](docs/structure.md) |
| Start a project, or move an existing one | [DLPR in your language](docs/your-language.md) |
| Compare it with Clean Architecture | [DLPR and Clean Architecture](docs/clean-architecture.md) |

Then, as you need them:

- [How a request runs](docs/requests.md): routing, access, input and scheduled jobs
- [Data](docs/data.md): repositories, clients and transactions
- [Output](docs/output.md): formatting, delivery and escaping
- [Dependencies and settings](docs/dependencies.md): wiring without magic
- [Errors](docs/errors.md): what to return and what to raise
- [Testing](docs/testing.md): what to test in each layer, and how to test the rules

The code examples are pseudocode, not any one language.

## Where it comes from

I run DLPR in production in two languages: PHP for web applications such as
[memorize.live](https://memorize.live), and Python for command-line tools. Neither framework is
public. The rules here are the ones the two have in common.

DLPR is what you reach for when you want to build something solid without pulling in a framework that
knows better than you do. The principles are stewardship principles wearing a tech costume: clear
ownership, no hidden dependencies, every piece doing one job. It should be simple enough to explain
to a junior developer in an afternoon, and strict enough to keep a codebase honest for years.

More at [dlpr.thepragmat.com](https://dlpr.thepragmat.com).
