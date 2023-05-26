The left image showcases an Inkrose card. The right image dissects the components of the cards into variables.

![card_deconstructed](https://github.com/gift-of-a-nightmare/Quillrose-Deckbuilder/assets/11156411/0038c736-d86a-4a53-9d63-f1835f371a73)

Of note is the following:
- A card can have up to 3 sigils.
- Ink splatters are determined by the cost of the card. (The edge of the card has a splatter of ink. The amount, and the colour of the ink splattered on the card is dependent on the symbols used for the cost. For instance, if a card has {K} {K} as its cost, it will have a Black splatter on the card, because {K}'s symbol is black. It will also have a larger splatter than a card that costs {K}, and a smaller splatter to a card that costs {K} {K} {K}. When mixed, the colours blend in the ink splatter, in a form of a gradient.)
- There are 4 rarities, a card always has one rarity.

PS: The cost, primary text, secondary text, and flavour texts can all have symbols. If we are going to make symbols query-able at some point, it would be useful to keep track of card symbols in a variable.


