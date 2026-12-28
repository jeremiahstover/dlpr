# The four layers

DLPR puts every piece of code in one of four layers. Each layer answers one question.

| Layer | Question | Holds |
|---|---|---|
| **Data** | WHERE does data come from or go? | Reading, storing, sending and receiving. It keeps data valid. It makes no policy. |
| **Logic** | WHAT do we do with the data? | Business rules and the steps that apply them. Decisions are made here. |
| **Presentation** | HOW do we deliver results? | Formatting: pages, text, JSON, message bodies. No judgment calls. |
| **Routing** | WHY is this code running? | Matching a request to the action it asks for. |

The questions are different on purpose. If two layers could answer the same question, nobody would
know which one a new piece of code belongs in.

## Which way calls go

```
Routing  →  Logic  →  Presentation  →  Data
```

Calls only go down. A layer may call any layer below it, so Logic can call Data directly without
going through Presentation. No layer ever calls up.

The order is about who calls whom, not about which way the data travels. When Logic calls Data to
load an order, the call goes down and the order comes back as its result.

Four rules narrow this:

1. **Routing is the only front door.** A web request, a typed command and a scheduled job all enter
   through Routing. No other layer has an entry point.
2. **Routing asks Logic, never Data.** The exceptions are reading configuration and the
   [starting function](#the-starting-function).
3. **Presentation is handed everything it shows.** It never fetches, it names nothing in Data, and
   it writes nothing.
4. **Logic hands back results, never a Data object.** If a service returns a repository, its caller
   can now reach Data, and rule 2 means nothing.

## The starting function

Something has to start the program, before any layer has run. That is one small function, and it is
the only code that may name every layer. It does three things:

1. Builds whatever outlives a single action, such as a database connection.
2. Hands the request to Routing.
3. Takes the finished reply and passes it on for delivery.

It decides nothing and formats nothing. Keep it small, because the rules don't protect it.

## What each layer may do

| | Data | Logic | Presentation | Routing |
|---|---|---|---|---|
| Read or write storage, call outside services | yes | through Data | no | no |
| Decide a business rule | no | yes | no | no |
| Format for a reader | no | through Presentation | yes | through Presentation |
| Know about the request (URL, headers, typed options) | no | [request checks](requests.md) only | no | yes |

Data does enforce structure: a required field, a unique email, a number that can't be negative.
Those are facts about what can be stored. "Orders over 5,000 need approval" is policy, so it
belongs in Logic.

## One action, one service call

Routing makes one call into Logic for each action. Shape that call around what the action needs,
not around how the data is stored.

```
# Routing
place_order(request):
    result = orders.place(request.customer_id, request.cart)
    return reply_for(result)

# Logic
orders.place(customer_id, cart):
    if cart is empty:
        return failure("The cart is empty. Add an item, then order again.")
    order = price(cart)
    return order_store.save(order)       # Data saves the order and its lines together
```

Keep related actions together in one service. An `orders` service with ten methods is easier to
read than ten classes with one method each.

A service method that only passes a call on to a repository is fine when that one read is the
whole action. Don't write one just to satisfy the rule.

## Every output is a Data destination

Data is where data comes from, and also where it goes. A web page, an email, a text message and a
file all leave through Data, as every input arrives through it. Logic decides, Presentation
formats, Data delivers.

Presentation returns what it made and never sends it. For an email, the service that asked for the
body passes it to Data. For the reply to a request, the starting function does. This is what lets
the same page go to a browser, a file or a test.

## Types sit beside the layers

Some types are used by every layer: a result, an email address, an amount of money. Put them in a
`types` folder beside the four layers. Every layer may use it. It depends on nothing else in the
project.

If you filed such a type inside one layer, every other layer would depend on that layer.

A type may carry the rules for its own value: making one from outside data, checking it, and
writing it out. An email address type can refuse text that isn't an email address. It can't decide
who may have an account, because that rule is about something else.

## Next

- [Where does this code go?](placing-code.md) if you have a piece of code in hand
- [Folders and names](structure.md) to lay out a project
