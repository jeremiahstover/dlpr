# Output

Presentation turns a result into something a reader can use: a page, terminal text, JSON, the body
of an email. It does nothing else.

## Hand it everything

Presentation gets every value it shows from its caller. It doesn't look up who is signed in, read a
setting or load a record.

```
# Logic
send_receipt(order):
    body = receipt_email.render(order.number, order.lines, order.total)     # Presentation
    return mail_client.send(order.email, "Your receipt", body)              # Data
```

This makes a template easy to trust. Given the same values it produces the same output, and it has
no way to change anything.

A template may loop over a list, or leave out a part that has no value. It may not work out whether
someone is allowed to see that part. Logic decides, and hands over the answer.

## Return it, don't send it

Presentation returns the finished output, and never sends it. A service passes an email body to Data
itself. The reply to a request goes back up to the
[starting function](layers.md#the-starting-function), which has it delivered. Printing from inside a
template joins two jobs, and the output can then go to only one place.

## One action, several formats

Don't write a second action because someone wants the same result as JSON. The action returns a
result, and Presentation formats it in the form the request asked for.

| Asked for by | Page or text | JSON |
|---|---|---|
| A web request | A browser's normal request | An `Accept: application/json` header, or an API address |
| A command | The default | A `--json` option |

Errors follow the same choice. A program that asked for JSON gets its errors as JSON.

## Make output safe where it is written

Text that came from outside can carry instructions for whatever displays it: a script in a page, a
control code in a terminal. Escape it in Presentation, at the point where it is written out, for the
place it is going. The same name needs different treatment in a page, a URL and a terminal.

Store the original text. Escaping it on the way in means guessing where it will be shown.

## Shared pieces

Define a header, menu or footer once, and use it everywhere. Hand it its values like any other
template.
