Follow these guidelines when developing in the backend.

# General

- Enable overcommit to automatically validate your code using tools such as RuboCop

# Architecture

- Don't put business logic in models or controllers. Use a service or a worker (if async)