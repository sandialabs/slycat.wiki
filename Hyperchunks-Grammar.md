    hyperchunks :== hyperchunk (semicolon hyperchunk)*
    hyperchunk :== arrays [slash attributes [slash hyperslices]]
    arrays :== slice (pipe slice)*
    attributes :== slice (pipe slice)*
    hyperslices :== hyperslice (pipe hyperslice)*
    hyperslice :== slice (comma slice)*
    slice :== ellipsis | range | integer
    range :== optint colon optint [colon optint]
    optint :== integer | empty