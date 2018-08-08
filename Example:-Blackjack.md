# Finding a Blackjack Strategy Using Evolutionary.Net


## Problem Conditions
No splitting, no surrender, dealer stands on soft 17.

## How it Works

The dealer has 10 possible upcards: 2, 3, 4, 5, 6, 7, 8, 9, 10, and Ace.  A Jack, Queen or King all count as 10.  For each upcard, a genetic program is generated to determine a strategy for that upcard.  The problem state data holds information about the player's hand, and various terminal functions look at this data and return a boolean value.

Due to the principle of closure, all nodes must be the same type, which in this case is bool.  Since the result of such an expression tree is too limited to help us determine a Blackjack strategy, in this case stateful functions increment a vote element in the problem state data if the parameter passed to that function is true.  This allows combinations of boolean conditions, with the final solution being the one that got the most votes - stand, hit, or double down.

## Example Result
![blackjack strategy program screenshot](https://github.com/GregSommerville/Evolutionary.Net/blob/master/images/blackjack_screenshot1.png)

In this screenshot, you see the resulting strategy for hard hands (those without an Ace) on the left.  Each column of the table indicates a dealer upcard, and the numbers along the left edge show the player's hand total.  The colored cells indicate whether the player should stand, hit or double-down.

On the right side, you see the resulting strategy for soft hands (those with an Ace).  A-10 is not listed because that would be a Blackjack (the player automatically wins), so no strategy is required.  Like the table on the left, the columns indicate the dealer upcards.