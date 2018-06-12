Hi! Welcome to HighScoreManager library.

The HighScoreManager library contains enough functions to run a simple leaderboard in your own game!

**How to install it:**
1. Add the folder HighScoreManager in your Project.
2. Add the HighScoreManager\lib in your Project Settings>Linker>General>Aditional Library Directories.
3. Add the file HighScoreManager.lib in Project Settings>Linker>Input.
4. Include the header file <HighScoreManager> in order to use the functions of the library.

**How to use it:**

Create a new object HighScoreManager. The constructor needs an integer that works like a TOP.
For example: HighScoreManager* HSM = new HighScoreManager(10) // Creates a TOP TEN leaderboard.

**Methods in class HighScoreManager:**

- HighScoreManager(int top) //
Construtor of the class.

- void AddScore(string name, int score) //
 Add new score to the leaderboard.

- bool RemoveScore(string name) //
 Remove score by name.

- bool RemoveScore(int position) //
 Remove score by position in table.

- Score* GetScore(string name) //
 Get object Score by name.

- Score* GetScore(int pos) //
 Get object Score by position in table.

- void SetTop(int val) //
 Set the top of the leaderboard (the amount of rows in table).

- void ShowScores() //
 Print out the leaderboard in console. 

- list<Score*> GetListScores() const  //
 Get the entire list of scores.

**Methods in class Score:**

- Score(string name, int score) //
 Constructor of the class

- string GetName() const //
 Get player name in score.

- int GetScore() const //
 Get amount of score in score.

