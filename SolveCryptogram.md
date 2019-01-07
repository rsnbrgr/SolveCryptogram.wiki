"SolveCryptogram" is a Python module that provides Twitter support for the SubSolver application.  The author created it for Twitter's [@SolveCryptogram](https://twitter.com/SolveCryptogram) account.

# Commands it recognizes
[@SolveCryptogram](https://twitter.com/SolveCryptogram) recognizes commands in the form of keywords often followed by English-language cryptogram text.  It might someday recognize other languages given the appropriate "corpus" text files for SubSolver.

## "help"
If [@SolveCryptogram](https://twitter.com/SolveCryptogram) receives a tweet in the form of `help` it will construct a reply string with a limited command set.  The keyword "help" is case-insensitive.

## "solve:"
_(Notice the colon)_

If [@SolveCryptogram](https://twitter.com/SolveCryptogram) receives a tweet in the form of `solve: {cryptogram}` it will construct a reply string with a solution set.  The keyword "solve:" is case-insensitive.  ALL text after the keyword must be the cryptogram.

## "decypher:"
_(Notice the colon)_

If [@SolveCryptogram](https://twitter.com/SolveCryptogram) receives a tweet in the form of `decypher: {cryptogram}` it will construct a reply tweet with the plaintext.  The keyword "decypher:" is case-insensitive.  ALL text after the keyword must be the cryptogram.

## "encypher:"
_(Notice the colon)_

If [@SolveCryptogram](https://twitter.com/SolveCryptogram) receives a tweet in the form of `encypher: {plaintext}` it will construct a reply tweet with the cryptogram for your plaintext.  The keyword "encypher:" is case-insensitive.  You can then delete your tweet so people can't solve it just by searching for the cryptogram text.