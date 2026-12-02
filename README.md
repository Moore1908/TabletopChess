# VR Chess 
Conor Moore A00331025
VR Application Development 3

## Contents
1. Concept and Goal
2. How It Plays
3. Technical Imports
4. Assets and thought behind it
5. Technical Difficulties
6. Limitations
7. Reflection
8. Repository

## 1. Concept and Goal
VR Chess is a full chess game played on a physical-scale board in VR. The goal is to checkmate your opponent. Play against each other as player white or black in a standard game of chess. In VR the point is to make chess feel real such as leaning over the board, picking up a piece, feeling it in your hand and putting it down on a square, the way you would at a real table. The player is told at every step who's turn it is and what piece was moved to where. Legal squares are highlighted, an illegal move is rejected. Captures and check have their own sounds and haptics, and the game shows a win or loss screen at the end.
<img width="940" height="649" alt="image" src="https://github.com/user-attachments/assets/4b67265e-804d-4210-a348-a62448fa2506" />

## 2. How It Plays

1. The player starts at the table, facing the board.
2. On their turn, the player grabs a piece with either hand.
3. While the piece is held, the squares it can legally move to are highlighted gold and if it is illegal it will turn red.
4. The player drops the piece on a square. If the move is legal, it snaps into place. If not, it goes back to where it started.
5. The turn passes to the other side, and this repeats until checkmate.

## 3. Technical Implementation
How it is used in virtual reality:
- Through project setup, I set up my oculus with the XR Origin rig, OpenXR and XRI input actions.
- With Locomotion, every time a player ends their turn it will teleport to the opposite side of the table for the next player to take their turn.
- Every piece is an XR Grab Interactable with a custom attach point. Pawns and all other objects can be grabbed and moved to their appropriate spots on the table. If it is illegal they will move back to the original spot and you must move them legally.
- Each square on the board is a socket that any piece on the board can snap into.
- There are many sounds inside my game such as a click pickup sound when you pick up a piece. There is a move sound for placing the piece down on the socketed square. A capture sound when defeating an opponent's piece and a hit sound when you hit them. An illegal sound to stop you from playing an illegal move. Finally a win sound for your victory at the end of the game.
- I have many activation events included also. There is a trigger highlighting in gold to show your legal moves with your pieces and also a trigger highlighted in red when your move is illegal. Any move made activates the event of the teleportation over to the other players turn.
- <img width="940" height="689" alt="image" src="https://github.com/user-attachments/assets/2be39958-4b89-476a-acd2-66a33f78a679" />
-<img width="940" height="673" alt="image" src="https://github.com/user-attachments/assets/84253c99-fb34-4ecf-809e-79767dcc90d2" />
- Direct and Ray interactors are used to directly grab pieces straight in front of you and the ray grab can be used later on in the game when your pieces move further away from you and up to the opposite side of the board when going for a checkmate.
- <img width="940" height="640" alt="image" src="https://github.com/user-attachments/assets/c302a3a8-7ec9-4de4-b05c-87a2db08b4f2" />
-<img width="940" height="628" alt="image" src="https://github.com/user-attachments/assets/7e159aaa-b6e3-45dc-aefb-3c43ae8023b5" />
- The board is stored as an 8×8 array.
- Each piece type has its own movement rules so to work out a piece's legal moves, the game generates its squares and then will throw out suggested areas in case your king is in check. 

### 3 Finite State Machine
The game flow runs as a finite state machine: 
This diagram goes through every way the states work:
    WhiteTurn: Start game
    WhiteTurn --> PieceHeld: Grab piece
    PieceHeld --> WhiteTurn: Illegal drop
    PieceHeld --> CheckGameState: Legal move placed
    CheckGameState --> BlackTurn: Game continues
    BlackTurn --> CheckGameState: Move made
    CheckGameState --> WhiteTurn: Game continues
    CheckGameState --> GameOver: Checkmate
    GameOver --> Restart
Using states made it easy to input when it isn't the player's turn, and to keep the win logic in one place.

### 3 Placing pieces and sockets and vector
When a piece is let go, the game will find the nearest square by changing the piece's position into the board's space and moving it to the nearest coordinated legal space. 

Vector3 local = boardTransform.InverseTransformPoint(piece.position);
int file = Mathf.FloorToInt(local.x / squareSize);
int rank = Mathf.FloorToInt(local.z / squareSize);
The game only enables the sockets on legal squares, an illegal drop sends the piece back to its starting square.

### Visual, Audio and Haptics
- Visual: legal squares light up while a piece is held and the king's square goes red when in check
- Audio: different sounds for placing a piece, capturing, check and checkmate
- Haptics: a light on hover, a firmer light on placing a piece, and a long hit on the piece when on capture

## 4. Assets and Creativity
My assets came from a low poly chess pack on the unity asset store which was very simple to implement over the greybox version I had begun with. Creatively I started by making the pieces myself with shapes. For example, with the pawn, I just used a sphere for the top, a cylinder for the body and an oval for its bottom piece. 
What makes this more then just your standard chess game, in VR I have made it possible to physically knock over captured pieces with ragdoll physics using the pieces Rigidbody. There is a nice themed environment around it aswell really making it feel realistic as you can play sitting or standing. 

## 5. Technical Difficulties
- Some problems I ran into at the start in early development was pieces snapping into the wrong squares. I had not set it so that pieces could be illegal yet. So I created the pieces logic customed to their real life rules and then making sure that when a legal move is being played it is obvious where you can move your pieces.
- I also had pieces falling through the board. The collider sizes were just all wrong and were too deep for the playable board. I fixed this by decreasing the size of the colliders and pieces rigidbody so when they touch the board they stick straight to the top.
- The ray interactor was also grabbing pieces on the opponent's turn without calling it illegal. I fixed this by giving some logic to each side of the board. The player and opponent both got to be told by the game which moves are illegal and which are legal. A player's piece that they want to play legally would be highlighted in gold and anything illegal that they tried to play would be highlighted in red and be immovable. 

## 6. Reflection
At the beginning chess seemed like a nice game to choose for a tabletop VR assignment as the rules are well known to me and are fixed. It turned out to be a fun and good test for me after the tutorials but it was a difficult test aswell as I ran into many problems along the way. This chess game had no room for loose interactions as even if a piece landed half a square off or the wrong piece was grabbed the game would break. Making the board's logic and VR interactions agree and work with each other was the hardest test of this project but I learned so much from this project. I am proudest of being able to figure out every piece's logic in the game and making the chess game fully interactable and work all the way down to checkmate. Something if I had more time on my hands is implement ai so that the player can play on their own against an ai opponent with different level difficulty and logic behind them. 

`[TODO: Link]`. The project was kept in git with regular commits and descriptive messages throughout development.



