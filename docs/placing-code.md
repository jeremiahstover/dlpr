# Where does this code go?

Ask these questions in order and stop at the first yes.

1. **Does every layer use it, and does it depend on nothing else in the project?**
   Put it in `types`, beside the layers.
2. **Is it about where data comes from or goes?** Data.
   - Your own storage: a repository
   - Someone else's service: a client
   - A file on disk: storage
3. **Is it about what we do with the data?** Logic.
   - A business rule, or the steps of an action: a service
   - A check on whether a request may go ahead: middleware
4. **Is it about how a result looks to whoever receives it?** Presentation.
5. **Is it about which action a request is asking for?** Routing.

## If you can't tell

The code is doing too much. Split it, then ask again for each part.

Take a function that loads a customer, decides whether they get a discount, and prints the price.
It gets a yes from three of the questions. It is three pieces of code: a repository method, a
service rule and a template.

## Common cases

| Code | Layer | Why |
|---|---|---|
| A database query | Data | It says where the data is |
| A call to a payment provider | Data | An outside service is a source and a destination |
| Sending an email | Data | It is a place output goes |
| The wording and layout of that email | Presentation | It is how the result is delivered |
| Deciding to send that email | Logic | It is a decision |
| "An email must be unique" | Data | It is a structural rule about what can be stored |
| "A customer who has spent 10,000 gets a discount" | Logic | It is policy, and it can change |
| Showing a date in the reader's time zone | Presentation | It changes how the date looks, not what it is |
| "May this person open this order?" | Logic | It is policy about a request |
| Matching `/orders/42` to an action | Routing | It says why the code is running |
| Opening the database when the program starts | None | The [starting function](layers.md#the-starting-function) builds what outlives one action |
| Reading a command's typed options | Routing | It works out what was asked |
| A work step run every night | Logic | The schedule only starts it, through Routing |
| A result that holds success or failure | Types | Every layer uses it, and it needs none of them |

## Helpers

A helper with no state of its own goes in the lowest layer that calls it. Calls go down, so every
layer above can still reach it.

Sometimes one low caller would drag a helper down to a layer where it doesn't belong. Hand that
caller the finished value instead, and leave the helper where it was.

## Signs that code is in the wrong layer

- A template asks for more data, or decides who may see something.
- A service reads a header, a cookie or a typed option.
- A repository contains a rule that someone in the business might change.
- An entry point builds a query, or makes several service calls and joins the results.
- Two places work out the same answer, each in its own way.
