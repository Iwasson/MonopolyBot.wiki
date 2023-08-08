Finished moving over class variables and methods. Converted all `generalChannel.send` statements as returns. All mentioned of `arguments` were renamed to `prompts` since functions inside of classes are constrained to JS' strict rules.

There are still some areas that need to be completed but I'm stuck until the other classes are finished:

1. Every reference to `myList` needs to be a request to the future `BoardManager`.
2. Every `drawCard()` needs to be a request to some future manager (`BoardManager`?).
3. The Function `getRandomInt()` is currently in the Player class but needs to move elsewhere.
4. Every reference to `playerList` needs to be a request to the future `BoardManager`.
5. The MoBot does not in anyway interact with the Player class. MoBot will be converted to something else in the future, but it’s important to recognize that there are no outside interactions with the Player class yet.
6. We may need to determine how `DeedCommand()` handles the `receivedMessage` argument or if the Player even needs to handle it since the request goes back to the future `BoardManager`.
7. In the `BailCommand` method, the Player class probably should’ve have access to the Community Chest or Chance decks. The lines `comDiscard.push` and `chanceDiscard.push` probably needs to be handled by another, future class.
