Welcome to the two-player-game wiki!

Welcome to the two-player-game wiki!

`**Game Details**`

Both players start with 3 lives. They lose a life if they mis-answer a question. If a player gets a question wrong, the game should output the new scores for both players, so players know where they stand.

The game doesn’t end until one of the players loses all their lives. At this point, the game should announce who won and what the other player’s score is.

As before, you can use gets.chomp to get input from users and puts for output.

Remember to have small and short methods that are responsible for discrete tasks.

Some example methods to get you started: * generate_question * prompt_player_for_answer * verify_answer

Remember to also seperate your I/O (Input/output) methods from your logic methods. Logic methods will not use puts or gets and instead change the state of the game or perform other logic that other methods will perhaps tell or ask the user about.

**Pseduocode**

    initialize player1_score to 0
    initialize player2_score to 0
    initialize player1_lives to 3
    initialize player2_lives to 3

    initialize generate_question method to create 2 random numbers to be added between 1 and 20

    loop until player1_lives OR player2_lives = 0
      generate_question
      present question to player
      get input from player
      if verify_answer
        player_score +1
        switch player
      else
        player_lives -1
        print scores
        switch player

      print winner
      print scores

**Files**

REPL - game interface and I/O methods
Logic_Methods

