"SolveCryptogram" is a Python module that provides Twitter support for the SubSolver application.  It exists for Twitter's @SolveCryptogram account.  It can respond to the following commands:

# "Help"
If @SolveCryptogram receives a tweet in the form of `@SolveCryptogram help` it will construct a reply string with a limited command set.  It is up to the calling program to send the reply string as a tweet.

# "Solve:"
_(Notice the colon)_

If @SolveCryptogram receives a tweet in the form of `SolveCryptogram solve: {cryptogram}` it will construct a reply string with a solution set.  It is up to the calling program to send the reply string as a tweet.

# "Decypher:"
_(Notice the colon)_

If @SolveCryptogram receives a tweet in the form of `SolveCryptogram decypher: {cryptogram}` it will construct a reply tweet with the plaintext.  It is up to the calling program to send the reply string as a tweet.