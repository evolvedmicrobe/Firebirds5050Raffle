# Firebirds 50/50 Raffle Advisor

Most raffles don't have an expected positive return on purchasing tickets, I found one that can!  If you find yourself in Palm Springs watching a Firebirds hockey game, they run a charity raffle where under the right conditions you can expect to get more money back than you put in.  This App tells you if the conditions are right.

[Try it out](http://evolvedmicrobe.com/fb5050.html)

Throughout the game they post the amount of money that you can currently earn in the raffle, and by logging the prize pool as it changes, you can figure out if you should buy tickets at the end of the evening and know your expected return.  Why does this work? The answer is that due to a unusually large 10X difference in tiered pricing, some people pay $3.33 per ticket while those who buy in bulk only need to pay $0.33 per ticket.  Logging the change in values let's you keep track of whether there is a lot of money and not many tickets, in which case you should bet.

Most of this repo was generated with Claude Code after giving the very quickly written prompt below.

And yes, this was my first hockey game, apparently I still find probability more fun than hockey, though the event was a lot of fun, the Firebirds seem like a great team, and this raffle raises money for charity, so not a bad time!

### The Claude Prompt

I’d like you to write a WebApp that will tell me if I should buy raffle tickets at a Coachella Valley Firebirds Game.

The raffle is described at this website: https://onevalleyfoundation.org/5050-raffle/ You can scrape that website to get a good idea of the contest and what past results have been like.

I have a central thesis.  Normally in a 50/50 raffle you can’t expect to make money, but in this raffle it might be possible to have an expected value >1 (meaning that the bet is financially favorable) because if enough people buy small sets of tickets at a high price per ticket, then for folks who can buy a large number of tickets at a low price per tickeet (e.g 300 tickets for $100),  may have the odds in their favor, even if 50% of the pot goes to the charity the auction sponsors.

First, confirm if this thesis is true and then show why it is.

Second, write a webapp to make this actionable.  One thing that isn’t explained in the online documentation is that at the live arena they regularly update a board showing what the current winnings might be, which allows you to tell what kind of bets have been placed, as the increments in the amount you can win reflect what amount of tickets have recently been bought (e.g. a $40 increase likely indicates $80 of tickets have been bought). That said, the result isn’t instantaneous, and may show many bets added to the prize pool by the time the user of the web app has recorded the amount.  So the incremental increase in the prize pool might reflect several bets and the web app should be conservative and assume the tickets that led to the increase in the prize were purchased at the best possible price.

A further complication, they round the prize pool off to an integer but don’t explain their logic (such that the numbers are always integers, but if someone buys $29 worth of tickets and half of that goes to the prize pool we don’t know if that’s a $15 or $14 increase, or if they wait until it becomes an integer amount before displaying the increase).  

The ideal webapp will allow the user throughout the game to look at the raffle prize board and enter the latest updated numbers, e.g. $100, $140, $240 as the game proceeds, the App should decide what the worst case scenarios for the distribution of raffle ticket buys amongst pricing categories would be, and calculate what the expected return from buying additional tickets at $100 for 300 tickets would be.

First, verify the assumptions above.  If this seems viable, come up with a plan to write an app and test it, present that to me to approve.


