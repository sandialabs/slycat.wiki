    hyperchunks :== hyperchunk (semicolon hyperchunk)*
    hyperchunk :== arrays [slash attributes [slash hyperslices]]
    arrays :== slice (pipe slice)*
    attributes :== slice_or_expression (pipe slice_or_expression)*
    hyperslices :== hyperslice (pipe hyperslice)*
    hyperslice :== slice (comma slice)*
    slice_or_expression :== slice | expression
    expression :== or_expression
    or_expression :== and_expression ["or" and_expression]
    and_expression :== comparison ["and" comparison]
    comparison :== identifier comparison_operator float
    comparison_operator :== "<" | ">" | "==" | ">=" | "<=" | "<>" | "!=" | "is" ["not"] | ["not"] "in"
    slice :== ellipsis | range | integer
    range :== optional_integer colon optional_integer [colon optional_integer]
    optional_integer :== integer | empty