"SolveCryptogram" is a Python module that provides Twitter support for the SubSolver application.  The author created it for Twitter's [@SolveCryptogram](https://twitter.com/SolveCryptogram) account.

# Commands it recognizes
[@SolveCryptogram](https://twitter.com/SolveCryptogram) recognizes commands in the form of keywords often followed by cryptogram text.  It currently only understands English commands and solves only English cryptograms but it could someday recognize other languages given the appropriate "corpus" text files.

## "help"
If [@SolveCryptogram](https://twitter.com/SolveCryptogram) receives a tweet in the form of `@SolveCryptogram help` it will construct a reply string with a limited command set.  The keyword "help" is case-insensitive.  It is up to the calling program to send the reply string as a tweet.

## "solve:"
_(Notice the colon)_

If [@SolveCryptogram](https://twitter.com/SolveCryptogram) receives a tweet in the form of `SolveCryptogram solve: {cryptogram}` it will construct a reply string with a solution set.  The keyword "solve:" is case-insensitive.  ALL text after the keyword is considered part of the cryptogram it will decrypt.  It is up to the calling program to send the reply string as a tweet.

## "decypher:"
_(Notice the colon)_

If @SolveCryptogram receives a tweet in the form of `SolveCryptogram decypher: {cryptogram}` it will construct a reply tweet with the plaintext.  The keyword "decypher" is case-insensitive.  ALL text after the keyword is considered part of the cryptogram it will decrypt.  It is up to the calling program to send the reply string as a tweet.