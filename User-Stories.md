1. * **Card:** As a player, I want there to be two Civilian ships (Clipper-3 and Dinghy-1) that sink after being shot once, so that there's more variety among ships.
  * **Conversation:** These should replace the Cruiser and Destroyer, as the assignment specifies.
  * **Confirmation:** 
    * The game includes a civilian ship named "Clipper" with length 3.
    * The game includes a civilian ship named "Dinghy" with length 1.
    * Both civilian ships sink after being hit only once. Other than this, they function the same as Military ships.
    * Cruiser and Destroyer are no longer in the game.

2. * **Card:** As a user, I want the Battleship and Submarine to be immune to scans, to diversify gameplay.
  * **Conversation:** We're assuming that only military ships are capable of stealth, so only the MilitaryShip class needs the stealth attribute.
  * **Confirmation:**
    * Battleship is not detected by scans.
    * Submarine is not detected by scans.
    * Any military ship with the stealth attribute is not detected by scans.
    * All civilian ships and military ships lacking the stealth attribute are detected by scans.