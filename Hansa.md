# Hansa (or Hanseatic League)

* [David's concept](http://www.daviddfriedman.com/Living_Paper/Hansa/hansa_instructions/hansa_instructions.htm)
* [Our implementation](https://rawgit.com/rpmcruz/price-theory/master/hansa/hansa.html)

Hansa intends to be the first trade-based strategy game where the idea is to find win-win advantageous deals for both nations, as a means to teach comparative advantage. It is the most complex of David D. Friedman's games.

The rules of original are not clear, but our implementation seems to simplify it by only allowing the player by proposing trades, and automatically the city allocates the rest of the laborers to whatever internal activities maximize utility. Also, only one trade is allowed per turn.

Some in-depth discussion is required. Some possible ideas:

- [x] initial version that has all the basic elements, and the underneath economic and math groundwork
- [ ] support more commodities: this makes it more complicated though
- [ ] map should be rethought as this was a first draft: we possibly want to base in the original Hanseatic league
- [ ] think the design through to make the game more appealing