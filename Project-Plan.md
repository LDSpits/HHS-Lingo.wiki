The goal of this project is to recreate the game "lingo" with a java swing application

### Short explanation
 - Team game
 - Crossover between masterminds and bingo

### game flow
 - 2 teams with 2 members
 - before the game starts a coin is flipped to determine the team that is starting
 - both team get a 5x5 bingo card with numbers between 1 and 70
 - 8 random numbers are discarded at the beginning of the game
 - goal: fill a horizontal/vertical or diagonal row of numbers for 100 euros, the turn is passed to the other team
 - a team gets an empty word card with 5 letters and 5 rows
 - the team tries to guess the words
   - if the letter is in the word and in the correct position the letter get's an orange circle
   - if the letter exists in the word but in the wrong position the letter gets a yellow circle
 - If the team guesses the word they win 50€ and every team member can grabble for a ball
 - if the team does not guess the word the other team get's **one** chance and a bonusletter
 - if the other team fails to guess the word they keep their turn and get a new word

### ball grabbling
If a team guesses a word correctly they can grabble for a ball
a full basket consist's of
 - 17 blue balls with numbers that correspond to the numbers on the bingo card
 - 1 blue ball with question mark
 - 3 red balls with gives the turn to the enemy
 - 3 green balls, grab another ball and keep the green balls. if the team has 3 green balls the team wins the jackpot and the balls get thrown back in the grabble basket

if "lingo" is achieved 
