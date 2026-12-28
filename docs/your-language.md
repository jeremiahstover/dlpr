# DLPR in your language

DLPR needs two things from a language: code can be split into files and folders, and into functions.
Classes, interfaces and a type system all help, but none of them is required.

## What to translate

DLPR says what each part does. Your language decides what it looks like.

| DLPR says | In a language with classes | In a language with functions and modules |
|---|---|---|
| Repository | A class that is given a connection | A module of functions that take a connection |
| Service | A class that is given its repositories | A module of functions |
| Result | A result class | A result type, a tagged value or a returned error |
| "Is handed what it needs" | Constructor arguments | Function arguments |
| Template | A template file | A template file, or a function that returns text |
| Route table | A data file or a list | A data file or a list |

Follow your language's own style for names, folders and errors. A program should look normal to
someone who knows the language and has never heard of DLPR.

## Two that exist

I run DLPR in two languages, for two kinds of program. Neither framework is public.

| | PHP, for web applications | Python, for command-line tools |
|---|---|---|
| A request is | A web request | A typed command |
| The route table is | A JSON file: URL to controller | A list in code: words to a named function |
| Entry point | A controller class with one method per action | One dispatcher that reads the table |
| Service | A class, given its repositories | A named function, which builds what it needs for that run |
| Output | Templates, or JSON | A function that returns text, or JSON |
| Checks before the action | Who is asking, access, input, forged requests | Input, permission to write, confirmation |
| Long-lived wiring | One place, read top to bottom | None. A command runs and exits |
| Layer rule checked by | A test in the suite | A test in the suite |

The rules on the other pages hold in both, with one exception: the Python front door prints its reply
to the terminal itself, where the PHP one sends its page through Data. Most of the rows in this table
differ, and those are the parts you get to choose.

## Start a project

1. Make the four folders and the starting function. Add `types` when you need it.
2. Write one action all the way through: a route, a service method, a repository method and a
   template. Keep it small and make it work.
3. Copy its shape for the second action.
4. Add the [test for the layer rules](testing.md#test-the-architecture-too) while the project is
   small enough to pass it.

Add checks, shared pieces and more folders when an action needs them.

## Bring it to an existing project

Move one action at a time, and keep the program working between moves.

1. Pick an action that you have to change anyway.
2. Move its queries into a repository.
3. Move its decisions into a service.
4. What is left should be reading the request and showing the result. Move the showing into a
   template.
5. Leave the rest alone until you have a reason to touch it.
