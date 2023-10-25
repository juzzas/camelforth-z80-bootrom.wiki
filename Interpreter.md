# Extending the Interpreter

## You what?

Forth is designed to be extensible. The Forth interpreter is the central workhorse.

To give CamelForth the ability to parse and interpret new number formats, etc., we have given it an optional vector to call if the default interpreter fails.


