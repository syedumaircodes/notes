# Types of functions

One of the easiest ways to keep your code clean is to separate functions by their job. Most fit into four buckets: actions, transformations, validations, and orchestrators.

## Action functions

Actions are the parts of your code that make things happen. They write to a database, trigger an API call, send an email, or append a line to a log file.

Because they interact with the outside world, their main job is to cause side effects. They rarely return data, usually giving back a success status or nothing at all. These functions are also called commands, handlers, or services.

## Transformation functions

Transformations take raw data, reshape it, and hand back something new. They don't touch the database, hit the network, or modify global state. They just map input to output.

These are your calculators and utility helpers. Think of a function that takes a messy, user-submitted email string, strips the whitespace, converts it to lowercase, and splits it into a username and domain. Because they have no side effects, these are the easiest functions in your codebase to test.

## Validation functions

Validation functions are the gatekeepers, protecting your system from bad input. They take data, check it against a set of rules, and return true or false. They should never modify the data or trigger external actions.

## Orchestrator functions

Orchestrators don't do the heavy lifting themselves. Like a conductor, they call other functions in a specific order to run a workflow.

You won't find raw calculation logic or database queries inside an orchestrator, just conditional logic that decides what to do next based on what the other functions return. Having a dedicated orchestrator means you can look at one file and understand the entire business process without getting bogged down in low-level details.
