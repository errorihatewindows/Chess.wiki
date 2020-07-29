Rules are checked on a board, with information already compiled in the Pieces classes

a move is valid if all of the following criteria are met:

Piece is your own                                                       -- trivial\
target is NOT your own                                                  -- trivial\
target is reachable by rules of given Piece                             -- where does this get checked?\
for pawn, target must be empty / enemy piece for specific move type     -- probably decently easy after prev. rule is implemented\
if not knight, path to target must be free                              -- where/how to check this\
after a move, own king must not be check                                -- probably just a giant loop through all pieces

extra rules:

Casteling:    king can swap with rook on baseline (in some way)\
en passant:   pawns can capture pawns that moved 2 fields\
transforming: pawns that reach bottom row transform to diffrent piece