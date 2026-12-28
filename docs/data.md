# Data

The Data layer is the only code that knows where things are kept and how they travel.

| Kind | Talks to | One for each |
|---|---|---|
| **Repository** | Your own storage | Table, or group of tables that make one thing |
| **Client** | An outside service | Service |
| **Storage** | Files on disk | Kind of file |

Repositories and clients are separate because they fail in different ways. Your database is close
and under your control. Someone else's service can be slow, change its answers or disappear.

## Save the thing, not the tables

Hand Data the whole thing you want to keep, and let Data work out how to store it.

```
order_store.save(order)                  # yes

order_store.insert_order(order)          # no: Logic now knows how
order_store.insert_lines(order.lines)    # the tables are arranged
order_store.update_stock(order.lines)
```

I call the second form the Tyranny of the Database. The tables begin to shape the business rules,
and the rules scatter to match the tables. Then a change to storage changes everything.

## Data owns the transaction

Logic decides which changes belong together. It says so by handing them to Data in one call. Data
makes sure that all of them happen or none do. Logic never opens or closes a transaction.

When a write depends on something you have just read, put the condition in the write itself: "take 50
from this account if it holds at least 50", then check whether anything changed. Reading first and
writing second leaves a gap for someone else to write in.

## Repositories

- The repository owns its queries. No other code knows the table and column names.
- Pass values to a query separately from its text. Never build a query by joining outside text into
  it.
- Return plain data, or nothing when there is no match. Finding no match isn't an error.
- Fetch related records in one query, not one query per row in a loop.
- Limit any list that can grow.

## Clients

- Wrap each service in one client, and use the service's own terms only inside it.
- Set a time limit on every call.
- Check that the reply has the shape you expect before you use it.
- Return a failure that says what went wrong: refused, unreachable, or an answer that made no
  sense. The caller needs to know which. See [Errors](errors.md).

## Store the decision

When the program decides something that another part will need later, store the decision, not only
the facts behind it.

Say a request is refused because it passed a limit. Record the limit that was applied and that the
request was refused. If a report has to work that out again, you have two copies of the rule, and
one day they will disagree.
