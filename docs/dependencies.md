# Dependencies and settings

## No magic

A reader should be able to start at the entry point and follow the program down, call by call,
without searching for what runs next.

So a piece of code is handed what it needs, by code you can read:

```
database  = open_database(settings.database_path)
orders    = OrderRepository(database)
payments  = PaymentClient(settings.payment_address)
service   = OrderService(orders, payments)
```

Avoid these:

- **A container that builds objects for you.** Nobody can see what was passed without running it.
- **A locator that code asks for what it needs.** The need is hidden inside the code instead of
  showing at its edge.
- **Global state.** Anything might have changed it.
- **Code that runs because of its name or folder.** Nothing in the program says so.

You write a few more lines, and nobody has to guess.

## Wire it in one place

Build long-lived things, such as a database connection, in the
[starting function](layers.md#the-starting-function).

A program that does one thing and exits may have nothing long-lived. It can build what each command
needs when that command runs. Don't build a wiring layer that has nothing to do.

## Add an interface when you have two

An interface with one implementation is one more step between the reader and the code that runs. Add
it when a second real implementation arrives. In a small codebase, that change is cheap to make
later.

Whether your language needs you to declare interfaces at all doesn't matter here. The rule is about
steps the reader has to follow.

## Settings

Reading a setting is reading data, so the reader belongs in Data. Routing may call it directly,
because a service in between would only pass the value on.

- **Read settings in one place** and hand down the values. Code deep in the program shouldn't read
  the environment.
- **Give each default one home.** Two defaults for one setting will come to differ.
- **Keep what differs between machines out of the code.**
- **Keep secrets out of the repository**, and out of logs and error messages.
- **Name the setting when it is missing**, and say how to set it.
