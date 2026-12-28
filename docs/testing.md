# Testing

The layers tell you what to test, and how.

| Layer | Test it by | Use the real |
|---|---|---|
| **Data** | Saving, loading and comparing | Storage engine, with a temporary database or folder |
| **Data clients** | Sending to a stand-in server that you control | Client code, including its time limits and failures |
| **Logic** | Calling the service and checking its result | Repositories over temporary storage, where they are fast enough |
| **Presentation** | Handing it values and reading the output | Templates |
| **Routing** | Sending a request in at the front door | Whole program |

Presentation needs no setup, because it is handed everything. If a template is hard to test, it is
probably fetching something.

## What to cover first

1. The path a user takes most, from the front door to storage and back.
2. Every refusal: not signed in, not allowed, bad input. The most serious bugs hide where something
   should have been stopped.
3. The expected failures of each outside service.
4. Any bug you fix, with a test that fails without the fix.

Give each test its own data, so that tests can run in any order. A test run has to report failure in
a way that another program can see, which usually means a non-zero exit.

## Test the architecture too

People forget rules, so have a test read the source and check the imports:

- Nothing calls up.
- Routing names nothing in Data except the settings reader.
- Only the starting function names every layer. List it by name in the test.
- Presentation names nothing in Data.
- `types` names nothing else in the project.

This is a short test in most languages. It lists the files in each layer, finds what each one
imports, and compares that with the rules.

If you are bringing DLPR to an existing codebase, start the test with a list of the violations you
already have. Refuse any new one. Take entries off the list as you fix them, and never add to it.
Give any permanent exception its own line, with the reason.
