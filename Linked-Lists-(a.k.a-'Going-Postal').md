# Linked Lists (a.k.a 'Going Postal')

I used an example in class comparing linked lists to a room with a mail slot on both ends. You get mail from one slot (with no idea where it actually came from) then do something with it, and send it out the 'next' mail slot that always sends it to the same place. After thinking about it for a while, I had no idea how deep this analogy actually went at the time. Here are my findings:

## throw new Error('Like any good rule...');

There are, however, only a few exceptions:

* The first room is called the 'head' office and only has one slot, addressed to one place to send stuff to: the 'next' mail-room.
* The last one whose 'next' mail slot's output is always null. _(So, an outbox directly attached to an incinerator? Sounds like Comcast's complaint department.)_ Having a 'next' mail-slot that looks out at 'null' is the only way you know you're at the end of the chain. That should be comforting. Nobody else but the 'head' office actually knows where they're located.

## Bureaucracy At the Speed of O(n)

We could add a mail-room/node after any point along the chain of mail-rooms/linked list by running through the mail-rooms, starting at the 'head' office asking who they address their letters to, a.k.a 'next'. If we end up at a mail-room addressing **their** letter to the mail-room _**we**_ want to send letters to (and not the 'null' dimension) then:

1. We create a new mail-room and give it a name (and maybe instructions on what to do with the stuff it gets).
2. Then we set **our** outgoing 'next' slot to the 'next' name that the last mail-room was sending stuff to. This way they'll never see it coming until it's too late.
3. Then we adjust **their** outgoing 'next' mail slot to **our** address. Now they'll forward mail to **us**, we'll do something to it and send it to the address **they** were previously sending it to. We've successfully inserted our mail-room in between the two.

## Linked List Hostile Takeovers

What if we decide that we're going to be the new 'head' office? Then we:

1. Create a new mail room and give it an address. This is a great first step. Existence is nice.
2. Point **our** 'next' mail slot to the address of the **current** 'head' office.
3. Move the 'head' office sign on **their** door to **our** mail room. Hostile takeover complete! **There can be only one!**

## All Work and No Play Makes Jack a NULL Boy

Or do we want to be at the tail end of this ridiculous chain of mail-rooms? Of course we do... Nobody else gets to look out of their outgoing 'next' mail slot at that beautiful dimensionless 'null' expanse. To be the last one we:

1. Create a new mail-room and give it an address. While you're at it, bolt on one of those fancy 'next' mail slots that lead to the 'null' dimension.
2. Walk the line of mail-rooms starting at the 'head' office and ask who they send stuff to 'next'. Keep going until you meet someone that says, "I only look out at 'null'." He may seem like a powerful, dimension-bending wizard, but don't be intimidated by this... it's just an act.
3. Finally reconfigure his mail-slot to point to your address. Honestly, this is where I tell you that this act of mercy has doomed you to endlessly peering into the 'null'. No good deed goes unpunished at this post office.

## Let's Talk About the Mail! Can We Talk About the Mail?

If there there are no other mail-rooms/nodes then the 'head' office and last mail-room are the _**same thing**_. Sure it _seems_ simple, but think of the implications:

That single node linked list is saddest mail-room I can think of. Just a guy with no co-workers, in a room creating stacks of letters... and then endlessly screaming, "_**BUT THERE IS NO CAROL IN H.R.! THERE IS NO PEPE SILVIA!**_" into some nihilistic 'null' void full of just **so much** nothingness. I swear I've had jobs like this, but at least I had my nights and weekends free.

## In Conclusion... The End

But seriously... I think that's a pretty good (if not slightly insane) analogy for linked lists. That was only a singularly (or linearly) linked list. There are a few others:

 * A doubly linked list. Now our node/mail-room's input slot doubles as an output slot to send something back to where it came from previously. But it only sends to the last and next place. Still, 100% more people sign your card on birthdays than a singularly linked list. Unless you're at the 'head' office... but now you can at least get a birthday card from _somebody_.
 * A circularly linked list. Now instead of the last node/mail-room endlessly peering into nothingness, they can sent stuff directly back to the 'head' for another run through the cycle. Some would call this "a vicious cycle", an [ouroboros](https://en.wikipedia.org/wiki/Ouroboros) or, more accurately, the way modern superhero movies are made.