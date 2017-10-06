## October 6th

- 20 x 20 board.
- 5 scouts
- 20 enemies
- Relatively small number of turns.

- 28 squares in the diagonal. 84 turns in the worst case.

Discussion:
- Should we start going to the outpost?
    - Pablo: no, move diagonally to explore more:
    - Sidhi: move diagonally first and then, instead of following the edge, make a turn and keep exploring the diagonal.
    - Jose: go for the outpost, assuming you will find landmarks or other players and would orient.
- Assumption: chances of not orienting yourself are pretty low.
- Jose: use a state machine to model the states of the player and use that to determine how it will act.
- Sidhi: let's have a player in the middle communicating information.
- Jose: let's use "meeting points": code the middle player to be deterministically in some positions every X turns.
- Pablo and Sidhi: let's make it not one position, but a range.
- Pablo: let's send the player in the middle to an outpost when the game is going to end.
- Jose: go to an outpost when the game is going to end should be a default behaviour.

Player in the middle: messenger.
Players in the squares: explorers.

- Pablo: maybe we could make the explorers to go to the opposite diagonal to increase the chances of finding another explorer and exchanging the information.
- Pablo: should we code the enemy avoidance?
- Jose: let's do it if we have time.

In the beginning of the game.
- Sidhi: Each player goes to a corner. 
- Pablo: first state is about orienting yourself.
- All: let's move diagonally in the beginning until we hit an edge:
- Pablo: it still makes sense to move diagonally, because we maximise exploration and we don't really need to go to the outpost.
- If we hit two edges, we know where we are for sure.

- Diagonal spiriling vs diagonal reflection.
- We will start with the diagonal reflection because it's easier to implement for now.
- Right now you have to move to a Landmark to get its location.
- Messenger priority should be going to an outpost, to orient himself as fast as possible. Different movement pattern.
- Scouts are committed to the moves. Even if you change your mind in the middle of a move, you cannot go back.

Tasks:
- **Sidhi**: Storing relative coordinates and reconstruct the path once you orient. We are already storing information about cells after we orient.
- **Pablo**: Messenger code and how to cycle through several positions.
- **Pablo**: Communication between players.
- **Jose**: State machine, with the state of making them go back once there are not many turns left.
- **Jose**: Move pattern for the explorers.
- **Sidhi**: Enemy avoidance pattern.
