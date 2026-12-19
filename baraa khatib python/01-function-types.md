# Types of functions

Separating functions by what they do is one of the simplest ways to keep code organized. Most functions fall into four groups: actions, transformations, validations, and orchestrators.

## Action functions

Any code that writes to a database, triggers an API call, sends an email, or appends a line to a log file belongs here. Because these functions interact with the outside world to cause side effects, they rarely return data. Most return a success status or nothing at all. You'll also see them called commands, handlers, or services.

## Transformation functions

Calculators and utility helpers fall into this category. They take raw data, reshape it, and return something new, mapping input to output without touching the database, hitting the network, or changing global state. Take a function that cleans up a messy, user-submitted email string by stripping whitespace, converting it to lowercase, and splitting it into a username and domain. Because transformations have no side effects, they're the easiest functions in a codebase to test.

## Validation functions

To protect your system from bad input, validation functions check data against a set of rules and return true or false. They should never modify the data or trigger external actions.

## Orchestrator functions

To run a workflow, an orchestrator calls other functions in a specific order. You won't find raw calculations or database queries inside it, only conditional logic that decides what to do next based on what those other functions return. Keeping that logic in one file lets you read the whole business process without sorting through low-level details.
