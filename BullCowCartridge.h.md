struct FBullCowCount

Here are the two variables used (Bulls and Cows) in the game and they are set to 0.

UCLASS

All variables are found in the public and private sections.

public:
BeginPlay() used at the beginning of the game
OnInput() so the player can put its answer
SetupGame() for configuration
EndGame() for finalization
ProcessGuess() to check and validate the response
IsIsogram() to check if the given answer is an isogram.
GetValidWords() will take an array of words and put them inside a list
GetBullCows() will count the player's near hits.

private:
HiddenWord is the word to be guessed
Lives are the number of attempts
bGameOver is the variable that will end the game.
Isograms is an array containing the words used in the game.