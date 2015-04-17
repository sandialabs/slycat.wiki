    hyperchunks :== hyperchunk (semicolon hyperchunk)*
    hyperchunk :== arrays [slash attributes [slash hyperslices]]
    arrays :== slice_expr (pipe slice_expr)*
    attributes :== slice_expr (pipe slice_expr)*
    hyperslices :== hyperslice (pipe hyperslice)*
    hyperslice :== slice_expr (comma slice_expr)*
    slice_expr :== ellipsis | range_expr | integer
    range_expr :== optint colon optint [colon optint]
    optint :== integer | empty