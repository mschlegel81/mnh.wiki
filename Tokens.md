# Tokens
MNH works with _tokens_ - all the time. There is no bytecode or similar internal representation.
This has a certain performance impact, but it also simplifies debugging (for the MNH developer) and makes a simple debug view for the MNH user possible.

Token sequences are internally represented as a linked list, because removing or adding an element somewhere in the middle of the sequence are the most frequent operations.

