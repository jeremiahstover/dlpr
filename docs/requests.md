# How a request runs

A request is anything that asks the program to do something: a web request, a typed command, a
message from a queue, or a scheduled job. They all follow one path.

```
request arrives
  → Routing works out which action it asks for
  → checks run: who is asking, may they, is the input sound
  → Routing makes one call to a service
  → the service decides, using Data, and returns a result
  → Presentation formats the result
  → the starting function passes it to Data, which delivers it
```

## The same action, three ways in

| | Web page | Command line | Scheduled job |
|---|---|---|---|
| What arrives | `POST /orders/42/cancel` | `shop orders cancel 42` | The clock reaches 02:00 |
| Routing matches | A URL and method | The typed words | The job's name |
| Who is asking | The signed-in user | The person at the terminal | The system |
| Service call | `orders.cancel(42, actor)` | `orders.cancel(42, actor)` | `orders.cancel_unpaid(actor)` |
| Presentation makes | A page or JSON | Text or JSON | A log line |
| Data delivers to | The browser | The terminal | The log |

The service doesn't know which one called it. That is the test of a clean boundary: you can add a
second way in without changing Logic.

## Routing

**Declare the routes in one place.** A reader should be able to open one table and see every action
the program offers, and what each one runs. The table can be a data file or code. It can't be
names that the program finds by scanning folders.

**Keep entry points thin.** An entry point takes values from the request, makes one service call,
and returns the reply. It holds no business rule, no query and no formatting.

**Resolve a short name before you match.** If `/profile` is another name for `/user/me`, or `ls`
for `list`, translate it first, so everything after that sees one name.

**Skip what a request doesn't need.** A stylesheet needs no sign-in check. Decide early what kind of
request it is, and run only the steps that kind needs.

## Checks before the action

Checks that apply to many actions run in a pipeline, before the action. They are policy, so they
belong to Logic. Routing runs them.

Each step belongs to one of three phases:

| Phase | What it does | What it must not do | Does its order matter? |
|---|---|---|---|
| **Before** | Adds facts to the request: the route, who is asking | Refuse the request | Yes. One step may need what an earlier step added |
| **Middle** | Reads the facts, and may refuse | Add facts that another step needs | Only for speed: refuse cheaply first |
| **After** | Works on the finished reply: headers, logging | Change the outcome | No |

"After" steps run on every reply, including refusals and errors.

A step that does two of these jobs is two steps. "Work out who this is" and "refuse if nobody is
signed in" belong in different phases.

You should be able to remove any middle step and still have a program that runs. If something breaks,
another step depended on what it added, so that part belongs in the first phase.

A refusal is a reply like any other. Return it, and let it be formatted and delivered in the usual
way.

## Who may do what

- **Closed by default.** An action nobody has set access for is refused.
- **Declare access beside the route.** A reader then sees what the action is and who may use it in
  one place.
- **Check before acting.** When the answer depends on the record ("is this their order?"), load the
  record, check, and only then show or change it.
- **Check once, for everyone.** Don't put the check inside a branch for one role, where another role
  can miss it.
- **Decide what a refusal gives away.** "Not found" and "not allowed" tell a stranger different
  things about what exists.

A command-line tool run by its owner may have no roles at all. The same place in the path then holds
its other guards, such as asking for confirmation before a delete.

## Input

Check the shape of the input before the action runs: which fields must be there, what type each one
is, which values are allowed. Refuse unknown or malformed input at this point, so the service gets
clean values.

Keep business rules in the service, and don't copy them into the shape check. Two copies drift
apart, and the vaguer message wins because it runs first.

**Treat a name from outside as text, never as a path.** To open a file someone has named:

1. Work out the full path, following every `..` and link.
2. Confirm that the path is still inside the folder you meant.
3. Only then open the file.

Checking that the file exists isn't enough. A file outside the folder exists too.

On the web, also protect any request that changes something against
[cross-site request forgery](https://owasp.org/www-community/attacks/csrf).

## Scheduled jobs

A scheduled job uses the same path. The scheduler is one more thing that knocks on the front door,
and the work itself is an ordinary service.

Four rules keep jobs safe to leave alone:

- **Safe to run twice.** A job that overlaps or is retried ends with the same result as one run.
- **One at a time.** Take a lock in a single step that only one process can win. Record when it was
  taken, so a lock left by a crash can be recognized and cleared.
- **Leave a sign of life.** Record the time of each successful run where a monitor can read it. A job
  that has stopped makes no errors, so silence has to be noticeable.
- **Log what happened, not that nothing did.** Entries for empty runs hide the ones that matter.
