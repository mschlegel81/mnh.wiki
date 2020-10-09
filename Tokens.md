# Tokens
MNH works with _tokens_ - all the time. There is no bytecode or similar internal representation.
This has a certain performance impact, but it also simplifies debugging (for the MNH developer) and makes a simple debug view for the MNH user possible.

Token sequences are internally represented as a linked list, because removing or adding an element somewhere in the middle of the sequence are the most frequent operations.
```
  P_token=^T_token;
  T_token=object
    next    :P_token;         //Pointer to the next element
    location:T_tokenLocation; //The location where the token was parsed
    txt     :T_idString;      //Token text if applicable
    tokType :T_tokenType;     //Token type
    data    :pointer;         //Data if applicable
    ... //functions follow
  end;
```

`T_idString` is a string type, currently an `AnsiString`. Using `ShortString`s instead is beneficial for performance (in some cases) but unneccessariliy limits the length of the string.

`T_tokenType` describes the type of the token. This can be something as simple as `tt_semicolon` or more complex tokens as `tt_userRule`.
Some token types never occur in the evaluation-phase but are handy during lexing, e.g. `tt_attributeComment`.

## Why token types instead of subclasses?!?
For performance reasons. If "all tokens are the same" on this fundamental level, we can _recycle_ them.
When a token is not needed anymore, it is collected by a recycler. The same recycler is also responsible for handing out new tokens - either by reusing a previous token or by allocating a new token.