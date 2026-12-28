# DLPR and Clean Architecture

DLPR asks the same questions as Clean Architecture, with fewer parts. If you know Clean, this page
shows what is the same and what is left out.

## What is the same

- Business rules don't know about the web, the terminal or the database's layout.
- Every piece of code has a place, and the place has a reason.
- You can change how something is stored or shown without rewriting the rules.

## What is different

| | Clean Architecture | DLPR |
|---|---|---|
| Between layers | An interface at each boundary | A direct call down |
| Logic and storage | Storage depends on Logic, through an interface that Logic owns | Logic calls Data directly |
| Business actions | Often one class for each use case | A service holding related actions |
| Output | A separate presenter behind an interface | A function or template that is handed values |
| Wiring | Often a container | Literal code that you can read |
| Folders | Not laid down | Two levels, named for the four layers |

The second row is the real difference. In Clean, Logic doesn't depend on Data at all. In DLPR it
does. Logic knows which repository it calls, but not how that repository stores anything. You give
up being able to swap storage without touching Logic's wiring, and in return you can follow a call
straight to the code that runs.

## When to use which

The extra parts in Clean protect people in a large team from each other. When a dozen developers
change the same code, an interface stops one of them from leaning on another's details by accident.

One developer, or a team of two to four who can talk to each other, pays for that protection on every
read and seldom needs it.

| Team | Use |
|---|---|
| 1 to 4 people | DLPR |
| 5 to 11 | Either. The protection starts to pay for itself |
| 12 or more | Clean |

These are my judgment from experience, not measurements.

Clean may also suit a small team when you already know that you'll have two storage engines, or when
the business rules must be shipped as a library on their own.

## Moving from one to the other

The two are close enough that you can move in steps.

- **From DLPR to Clean:** add an interface where Logic calls Data, and split the services into use
  cases. The rules themselves don't move.
- **From Clean to DLPR:** where an interface has one implementation, call that implementation
  directly. Then gather related use cases into services.
