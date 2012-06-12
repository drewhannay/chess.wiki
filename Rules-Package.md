Here follows a brief description of how the Rules package works, and how the different files interact. It is highly encouraged that you read all documentation in the Rules package before attempting to modify code; this page is merely here to help provide some insight on the structure of this package, not as a substitute for reading the documentation. 

### General Layout

Every chess game will have a single Rules object for each player, which will contain objects to model the different types of customizable rules. These types each have their own class. 

AdjustTeamDests determines which moves are legal for a player given the other possible moves. AfterMove determines what must be done after a player's move is finished. CropLegalDests, which is similar to AdjustTeamDests, determines what moves are legal for a particular piece, but does not take legal moves for other pieces into account. EndOfGame is responsible for deciding when the game is over and notifying the rest of the program. GetBoard determines onto which board the move will take place. In classic chess there is only one board, but some variants require multiple boards, so game play make take place on one of several boards. GetPromotionSquares is used for deciding which squares a piece may promote on; in classic chess, only the back row squares are promotion squares. NextTurn decides which player is to move next. ObjectivePiece provides access to the piece whose capture results in the end of the game. Finally, Promote is responsible for determining to what type of piece a piece promotes.

You may have already noticed that these types of rules actually seem more like methods than classes. In a way, this is so. In some cases, however, it is nice to be able to use multiple of these "methods" for a single chess game. For example, we may want to do more than one thing after a game is over, depending on the way the variant has been set up. In order to encapsulate this, each of the rule type's classes has one method for every feature, and then the class has a list of methods to perform, using reflection. Each class has an "execute" method, which calls all the appropriate methods for the particular object, and has an interface providing the ability to add to this list of methods. This is done at runtime, when the user chooses to play a particular chess variant. 

Each method has a corresponding "undo" method, necessary because players are able to undo moves, and because in order to check whether a move would place a player in check, it is necessary to first perform the move, then undo it. There is a similar list of "undo" methods, which are set at runtime using reflection. 

### Rules.java

As noted above, each Rules object contains an object for every type of rule. Whenever that rule needs to be applied (or undone), it uses the corresponding object to do so. This class really does very minimal work; it has getters and setters for each of the objects, and calls the execute and undo methods, but delegates most of the real work to its instance variables. 

### Description of the variants each rule type supports
COMING SOON