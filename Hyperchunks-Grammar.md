    hyperchunks :== hyperchunk (semicolon hyperchunk)*
    hyperchunk :== arrays [slash attributes [slash hyperslices]]
    arrays :== slice (pipe slice)*
    attributes :== slice (pipe slice)*
    hyperslices :== hyperslice (pipe hyperslice)*
    hyperslice :== slice (comma slice)*
    slice :== ellipsis | range | integer
    range :== optional_integer colon optional_integer [colon optional_integer]
    optional_integer :== integer | empty