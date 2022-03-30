void UBullCowCartridge::BeginPlay()

This is where our game starts, with Super::BeginPlay to avoid problems, Isogram line of code to get the valid words.

And the SetupGame() class that will be explained shortly.


void UBullCowCartridge::OnInput()

It will ask the player for an answer, and if the answer is wrong, the screen will be cleared, the player will lose an attempt and SetupGame() will be run again, otherwise the answer will be processed and the player's win will be counted.


void UBullCowCartridge::SetupGame()

A text will appear welcoming the player "Do you want to play?"

FMath::RandRange to get a random word from the word list.

Lives will be defined by word length multiplied by 2.
bGameOver is hardcoded to false.

The game will ask the player to guess the word with as many of its number of letters.
This is a debug line, just for testing and code functionality.
And then the game will ask the player to give his answer.


void UBullCowCartridge::Endgame()

This class will set bGameOver to true and will end the game with a text asking the player to try again by pressing Enter "Press enter to play again".

void UBullCartridge::ProcessGuess()

If the player's answer is the same as Hidden Word, then the game will print a "congratulations" to the player ("You have won!"), execute endgame() ending the game and return.

If the answer size is smaller than HiddenWord, the answer will be declined without debiting life points and a message telling you to try again and showing the number of lives will be displayed ("Sorry, try guessing again! \n You have %i lives remaining") and will return.

If the answer is not an isogram, the answer will be rejected and will be told that such a guess is not an isogram ("No repeated letters, try again!") and will be returned.

The game has a system to take Lives from the player if the answer is invalid.

If the amount of lives is less than or equal to 0, the game will clear the screen, show that the player has no lives left and present the correct answer and then execute EndGame() and return.

This line will show the player's score.

It will print how many bulls and cows the player has.

The game will ask the player to try again and show the number of life remaining.


bool UBowCartridge::IsIsogram()

For each letter, we start at element [0], compare against the next letter until we reach [Word.Len() -1], if any are the same, return false.


UBowCartridge::GetValidWords()

If the word is greater than or equal to 4 and less than or equal to 8 and is isogram, it will be selected as a valid word and the code will return the same word.


UBullCowCartridge::GetBullCows()

This is the part of the code where the player's bulls and cows will be verified and counted.