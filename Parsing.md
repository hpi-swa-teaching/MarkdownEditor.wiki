Here is a simplified sequence diagram for parsing.
In this example you can see how the block structure is parsed from the input text `> # Hallo`

![Sequence diagram of Parsing Strategy](images/MarkdownEditor_Squeak_parser_sequence_diagram.png)

Both block and inline parsing are implemented according to parsing rules defined in the [Common Mark Spec](https://spec.commonmark.org/0.30/).
It is not a reference implementation.