[[Error Management Design Patterns]]
# Dead letter pattern
- Skip invalid events, let the correct ones continue to be processed

Have to handle 2 types of errors
>Transient error - often temporary, will eventually recover automatically
>Nontransient error - Not temporary, will never recover without manual intervention

Identify where the code can fail - could be custom mapping or something else - Wrap it in a try catch,
Should include failed message as metadata. Can use teh [[Metadata Decorator]] pattern to help

[Error Management Design Patterns]: <Error Management Design Patterns.md> "Error Management Design Patterns"
[Metadata Decorator]: <Metadata Decorator.md> "Metadata Decorator"
