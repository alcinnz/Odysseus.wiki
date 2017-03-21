One current problem with Oddysseus is that the persistance is quite mediocre, tab history isn't persisted, and closed tabs can't be restored. These issues may appear unrelated, but the same work would fix them all. 

The underlying issues for performance are three-fold:

1) I don't persist too much information
2) I don't have a way to restore tab history
3) I don't connect to all the events that can change persisted state.

To fix the problem of not persisting enough data, it would help to initialize an SQLite database. Add abstractions for constructing GObjects from table rows and loading their properties into queries (it shouldn't be that hard to add an adaptor between GObject properties & SQLite Values) and it should be trivial to hook tabs and windows up to a database.

To provide a way to restore tab history, I could load the database data into an internal webpage which uses the pushstate API to construct tab history. This page could even speed up application launch further by delaying load into the tab's focused or after a short delay. 

As for the final issue, the solutions obvious: connect to more events. I'd abstract this as a Trait which OddysseusWindow specially integrates. 

Once these are fixed, the persistance logic can restore (and even persist) closed tabs the same way it restores tabs at start. 