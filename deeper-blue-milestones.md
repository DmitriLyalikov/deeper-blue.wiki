# Phase 1 
An engine that can follow the rules of chess and generate moves. 
* program in the rules of chess. 
* Program in the starting board, 
* algorithm that generates all legal moves from each position. 
* Build a recognizer for when the game is over.

Parts:
Way of storing position
generating all legal positions that could follow from given positions
way of evaluating every position (how good the move is)
algorithm to effectively select the move searching the tree of possibilities

ChessGame:
positions: List<Position>
currentPosition: Position

makeMove(Position): void
bestMove(Position): Position

Each square is represented by a value:
0: empty
1: white pawn
2: white knight
3: white bishop
4: white rook
5: white queen
6: white king
-1: black pawn
-2: black knight
-3: black bishop
-4: black rook
-5: black queen
-6: black king

squares: byte[]
moveNumber: int
whiteAllowedCastle: boolean
blackAllowedCastle: boolean
enPassant1: int
enPassant2: int

+ isCheckmate() boolean
+ is Stalemate() boolean
+ evaluatePosition() float 
+ possibleMoves() Collection<Position>

64 squares represented by array of bytes. Each byte corresponding to a piece (white or black)
or an empty square. 

also flags attached to a position. We need to know if castling happened if there is an en-passant possible and 
which move we are on. This is to determine if it is white or black to move.


