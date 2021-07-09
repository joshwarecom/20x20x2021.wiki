## About

People have been talking about procedural generation. This section is not about how to generate a _story_ or use AI to generate content, but instead these are some notes on investigation i have done into games based on clues. Such as detective games, murder mysteries etc.

The basic idea is; how to make a dynamic clue based game where the clues are auto generated, or at least randomised.

## Zebra Puzzle

There is a class of logic puzzle games, mostly done on paper, where you are given a set of clues and have to "solve" the puzzle.

Usually these solvers are "grid-based".

The canonical example of this is the [Zebra Puzzle](https://en.wikipedia.org/wiki/Zebra_Puzzle).

```
The following version of the puzzle appeared in Life International in 1962:

        There are five houses.
        The Englishman lives in the red house.
        The Spaniard owns the dog.
        Coffee is drunk in the green house.
        The Ukrainian drinks tea.
        The green house is immediately to the right of the ivory house.
        The Old Gold smoker owns snails.
        Kools are smoked in the yellow house.
        Milk is drunk in the middle house.
        The Norwegian lives in the first house.
        The man who smokes Chesterfields lives in the house next to the man with the fox.
        Kools are smoked in the house next to the house where the horse is kept.
        The Lucky Strike smoker drinks orange juice.
        The Japanese smokes Parliaments.
        The Norwegian lives next to the blue house.

Who drinks water? Who owns the zebra?
```

In their raw form, they are a bit boring unless you are into these sorts of logic puzzle. But you could take a simplified version of clues (or scalable for difficulty) and work them into, say, a mystery game, also chuck in a lot of "red herrings" and dead ends. And you might have a game.

Cluedo is an example of this kind of game.

Here another one:

[Murder at Brainteaser Mansion #3](https://www.braingle.com/brainteasers/41875/murder-at-brainteaser-mansion-3.html)

>Five guests, Mr. Rose, Ms. Tulip, Sir Daisy, Lord Pansy and Miss Lily, were all invited to an exclusive party at Brainteaser Mansion. However, during the long, dark night, the owner of the spectacular mansion, Mr. Death, was found dead in his office. The trouble is, every member of the party went into his office, each at a different time, with a different weapon, motive and clue that incriminated them. From their statements below, can you work out who killed him?

> Mr. Rose's statement: "I didn't do it. I never left a footprint because a woman did. I entered the room before the person who took in the poison. I must say though, she was in there for a quarter of an hour before someone else went in!"

> Ms. Tulip's statement: "Okay, I admit it! I took in the revolver, even though my motive wasn't revenge. A man entered the room after me and his motive was either rage or blackmail."

> Sir Daisy's statement: "All I know is, I did leave a fingerprint, but that doesn't explain why Miss Lily lost a hair, does it? Oh yes! The person who entered seventy minutes before me took in the lead pole."

> Lord Pansy's statement: "I entered after a woman, who did not take in rope because the last person to visit him did. I was in there for more than thirty-five minutes confronting Mr. Death with my motive, which, may I say, wasn't greed or blackmail."

> Miss Lily's statement: "Yes, you caught me! My motive was jealousy, but it wasn't as bad as that man's blackmail motive, who entered at five minutes past nine. I entered before another man who left the incriminating clue of the blood drop."

> The person who entered the room at half past ten is the real killer. Who did it?

Here's a more obvious _grid_ example:

[The Mysterious Murder of Mr. Mentum](https://www.braingle.com/brainteasers/50389/the-mysterious-murder-of-mr-mentum.html)

> Two nights ago at a dinner party, Mr. Mentum was killed by one of his guests. Detective Dens was put on the case and took statements. But the good detective is getting a tooth pulled today so you, a rookie officer, are called in to take on his case. From his notes you glean the following information about people's whereabouts and potential murder weapons:

> Names: Fawn, Jake, Kyle, Lance, Sara
> Rooms: bedroom, conservatory, dining room, observatory, sitting room
>Weapons: candlestick, gun, knife, poison, rope

>Either Lance was in the dining room, or the man with the knife was in the sitting room.
> Either Jake had the rope, or Lance was in the observatory.
> Either Kyle was in the conservatory, or Jake was in the bedroom.
> The five suspects are Sara, the person in the bedroom, the person in the dining room, the person with the rope, and the person with the knife.
> The woman with the poison was not in the dining room.
> The rope was in the sitting room, and the gun was in the bedroom.

> After some intense scrutinising and a couple cups of coffee, you take your solution of each person's location and weapon of choice to the police. Since the body was found in the observatory, they know just who to bring in for extra questioning.

I wrote a program to solve these "grids". The following is thus solved:

```
             WEAPON                         ROOMS
             candl gun   knife poiso rope   bedro conse dinin obser sitti
---------------------------------------------------------------------------
Fawn         x     1     x     x     x      1     x     x     x     x
Jake         x     x     x     x     1      x     x     x     x     1
Kyle         x     x     1     x     x      x     x     x     1     x
Lance        1     x     x     x     x      x     x     1     x     x
Sara         x     x     x     1     x      x     1     x     x     x
--------------------------------------------
bedroom      x     1     x     x     x
conservatory x     x     x     1     x
dining room  1     x     x     x     x
observatory  x     x     1     x     x
```

And read off, Kyle was in the observatory and had the knife.

## Reverse Puzzle

So now imagine you start with a completed grid then _rub out_ some facts, providing you can still _solve_ the grid, then the missing facts can be replaced by clues.

The facts removed and the clues can be auto-generated for each game, as can, for example, the names of the suspects, the murder weapons and so on, just by changing the labels.

A while back there was a discussion about this on SO [here](https://stackoverflow.com/questions/14569375/algorithmically-generate-a-zebra-einstein-puzzle). A few other suggestions were put forward.

## Conclusion

We could build a dynamic "clue-based" game, that if given enough variations could be interesting. Additionally, it could be made not _too much_ like a logic puzzle, which would increase appeal to the wider gamer.






































