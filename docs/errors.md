# Errors

Sort a failure by one question: **could you have known this might happen?**

| | Expected failure | Surprise |
|---|---|---|
| Examples | The email is taken. The service is down. A setting is missing. The input is wrong. | A bug: a function called with a value it can never accept |
| What to do | Return it | Raise it (throw, panic, abort: whatever your language calls it) |
| Who acts on it | The caller | The developer |

## Return expected failures

A service returns a result that is either a success with its data, or a failure with a message. Use
the same result type everywhere. It belongs in [`types`](layers.md#types-sit-beside-the-layers).

```
result = accounts.create(email)

if result failed:
    return show_form(email, result.message)
return show_welcome(result.account)
```

The caller can see that the call may fail, and the failure travels back along the same path as a
success.

Many languages already have a form for this. Use yours: a result type, a returned error value, or a
small class of your own.

**An outside service being down is expected.** You can't know when it will happen, but you know that
it will.

## Say what went wrong and how to fix it

Write the message where the failure happens. That code knows the most about it.

- Poor: `Request failed.`
- Good: `The payment service refused the key. Check payment_key in the settings file.`

Give the cause in a form code can read too, when the next step depends on it. "The address is wrong"
and "the service is down" need different actions, and nobody should have to search the message text
to tell them apart.

## Raise surprises

When a caller breaks a function's rules, stop. Name the value that was wrong. Returning a failure
here would make every correct caller handle a mistake it can't make.

Catch surprises in one place, at the outer edge of the program. Log the detail there, and give the
person a plain reply.

A surprise is the program's own fault, so say so: a server error on the web, a non-zero exit from a
command. Never tell the user that they made a mistake because your code raised something.

## Two readers

The person running the program needs the full cause. A stranger using a public site needs to know
that it failed and what they can do next.

Send the detail to the log. Send the stranger a general message, without setting names, paths or
queries. In a tool you run yourself, you are both readers, so show the cause.
