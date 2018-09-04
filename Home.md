# Progress

### day 1

- googled the tool for managing projects - `stack`
- playing with `stack`, creating HelloWorld... additional troubles due to using haskell in docker (far from being pro in this)
- googled for light web frameworks / libs... chosen `warp`, added it to dependency (hope I did it right)... While `stack` (or `cabal`?) is downloading it I wonder, if these guys have idea what "light" means... :)
- succeeded in starting basic warp example, found myself lacking knowledge of incoming docker ports setup (fixed)

### day 2
- tried to make `post` updating some state and `get` returning it
- broke my brain around io and monads related stuff
- kicked around bytestrings, conversion, imports, cabal hiding
- ended up with code updating and reading file
- at evening played a bit with neo4j, read about hasbolt and some auxiliary topics
- failed to try hasbolt from ghci (supposedly due to not understanding required imports)

### day 3
- after some kicking succeeded in running two example lines of hasbolt readme, printing nodes
- btw, found `movie-database` example by P.Yakovlev and pondered whether I should try to modify it for my purposes - however, dismissed the idea as the code is bit more advanced than I intend my solution to be
- oh my, at last I have an endpoint returning `Molecule` as fetched from Db by its Id (breaks on wrong Id, sure)

### day 4
- spent several hours trying to make general function for http response, which can accept some "showable" type or optionally `Maybe`, returning 404 only if it got Maybe with Nothing
- at last realized the approach probably is too "erlangish" and instead made functions return unified results; don't feel very pleased but it looks less or more sane
- implemented `post` for adding molecules

### day 5
- some code sanitizing (grooming imports etc)
- learned about `responseFile` and created simple web UI along with endpoints
- for now UI allows browse molecules and add them
- learned a bit about typeclasses to change `show` of Molecule
- started adding `Catalyst`, but found some generalization may take place
- created typeclass `Persistent` for entities, refactored them to separate files
- added endpoint for retrieving `Catalyst`, going to continue with generalization

### day 6
- at this point I feel myself more sure in my ways with haskell
- continued generalization, ended with endpoints for `Catalyst`
- kicked around trying to make entities either of `Read` or `Readable` - at last come to conclusion that I can't find out how to return the specific type - so left it for future (with some simple workaround)
- added support for `Reaction` (only storing endpoint for now, as retrieving should show it with all incident edges and nodes)
- prepared more test data and created random graph generator (curl poster for it is yet wanted)
- added endpoints and DB methods for storing all three relations, looks nice in DB browser

### day 7
- learned about query for searching the path and added endpoint
- added UI for Catalysts and Reactions
- added endpoints for adding Reaction components (links) and then UI for them
- worked long to create representation of all components when fetching reaction
- added UI elements for `path_find` endpoint
- extended `README` and created demo video

### day 8
- recollected idea to add env variables (`Config.hs` module)
- final run of `hlint` to cleanup "redundant brackets" etc

---
### Complaints
- Wai/Warp don't look like prettily documented, see for example [responseFile](http://hackage.haskell.org/package/wai-3.2.1.2/docs/Network-Wai.html#v:responseFile), here `FilePart` relies on guessing
- mess of `C8`, `LC8`, `Text` and others
- hasbolt throws errors (?) on database errors - and it seems the language don't have means to specify this in signatures
- record fields are global for the module, I understand what it is for, but seems like people don't feel it very convenient :(