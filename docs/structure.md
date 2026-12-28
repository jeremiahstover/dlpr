# Folders and names

## Two levels

Use two levels of folders. The top level is the layer. The second says what kind of thing is
inside.

```
data/
    repositories/     your own storage, one per table or group of tables
    clients/          outside services, one per service
    storage/          files on disk
logic/
    services/         business rules and the actions that apply them
    middleware/       checks that run before an action
presentation/
    orders/           templates, one folder per area of the application
    shared/           pieces used by more than one area
routing/
    actions/          one thin entry point per action (often called controllers)
types/                beside the layers, used by all of them
```

Create a second-level folder when you have something to put in it. A small tool may need only one
file per layer.

Don't add a third level. If a folder has grown too large to scan, look for a second kind of thing
inside it, or for a second application.

The starting function, tests, documentation and configuration files sit outside the layers.

## Siblings look alike

Write every repository in the same shape as the other repositories, and every client in the same
shape as the other clients. Someone who has read one then knows how to read them all. For a new
team member, the structure is the introduction: "read this client, it's the simple one, then add a
feature to the complicated one".

## Names

Use your language's own conventions for capitals and separators. DLPR adds these:

- **Name the layers with the four words.** Data, Logic, Presentation and Routing, or the closest
  form your language allows. Don't invent new names for them.
- **Say what kind of thing it is.** `OrderRepository`, `PaymentClient` and `OrderService` tell the
  reader the layer and the role. In a language that names by module, the folder can say it instead:
  `data/repositories/orders`.
- **Write names out in full.** `repositories`, not `repos`.
- **Use one word for one idea.** If it is a customer in the database, it is a customer in the
  service and in the template.
- **Name a service method after what the user is doing.** `place`, `cancel` and `refund`, not
  `insert_row`.
