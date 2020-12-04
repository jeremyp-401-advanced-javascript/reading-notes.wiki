# How to Think Like a Programmer — Lessons in Problem Solving - Notes
*Original Article by Richard Reis - April 10, 2018* - [Link](https://www.freecodecamp.org/news/how-to-think-like-a-programmer-lessons-in-problem-solving-d1d8bf1de7d2/)

*(Ed: I like the topic so much I pretty much rewrote the article; but mine has 100% less Steve Jobs pull quotes and 100% [more apples](https://www.youtube.com/watch?v=WOP5mSpLQDU) than the original. Who's to say which is better? They're like apples and oranges.*

## Problem Solving Solves Problems (Even if That Problem Involves Apples)

Problem solving skills are incredibly important, to the point of being a first priority skill for almost all employers. Without a system for problem solving you might:
1. Try a solution.
2. Try another solution if that doesn't work
3. If that fails keep trying step 2 until you get lucky.

This _could_ work, but you'll likely waste quite a bit of time. Trust me, I've been there too. A lot. But there's a better way: having the right framework for solving problems. Sure, everyone is different, but having a good set of principles can help anyone solve problems quicker.

## 1. Understand the Problem (The Most Important Step)

You need to be able to define the problem before trying to solving it. It may help to try to write the problem down, or try explaining the problem to someone else or even a group of people: from a small child to an expert. In fact, here's a video of IBM's Dr. Talia Gershon explaining quantum computing while doing exactly that: [https://www.youtube.com/watch?v=OWJCfOvochA](https://www.youtube.com/watch?v=OWJCfOvochA)

>"If you can’t explain something in simple terms, you don’t understand it."
>
> — Richard Feynman (Completely Awesome Quantum Physicist) 

In our example we're going to sell apples. More accurately, we're going to sell apples from an orchard by driving them to a farmer's market. This is definitely not the usual programming example which involves shifting letters around or bending math to our will. How would we define our apple problem? 

```
We can make money selling apples. 
However, we're starting completely from scratch and need a solid plan for selling apples at a farmer's market.
```

## 2. Plan

Write down as many steps and you think will be necessary to solve the problem. It might be helpful to think of step as "If I'm given X, what do I need to output Y" or "If I need Y, what do I need to do to X to get there?" In programming this can effectively accomplished with comments. 

I've written entire programs from nothing but my initial comments. The added bonus to comments (they start with // in JavaScript) is that they help you stay on task and remember the original intention of a certain step. For example, we need to sell apples from an orchard at a farmer's market. 

**Problem: Figure out how to sell apples from the orchard at the farmer's market.**
 - // Where are the apples? (We'll need an orchard)
 - // Fine enough, but how do they get picked? (We'll need some equipment)
 - // Okay, but what about storage? (Probably baskets and crates... maybe the same place we get picking equipment?)
 - // I'm not carrying a crate on my back for miles. What about transportation? (We'll need a truck)
 - // So we'll have a truck full of apples. How to we get a booth at the market to sell them? (We'll need a market)

**Clearly** we need a lot more steps, but we've got the basics down. That should be good enough to move on to...

## 3. Divide and Conquer (The Second Most Important Step)

Obviously we need to split the problem into more steps. A pretty good rule could be to keep splitting steps until they can't be split anymore. 

Unless the apples are already picked and being displayed at a farmer's market we really haven't solved much yet. Let's split just one part of the problem with a few questions: Where do we store the apples while: we're picking them from the tree, after picking them from the tree, during transport, to take them from transport to the farmer's market stand? Wait, where do they go on the stand?

This kind of sub-division should give you sub-problems you may or may not already know the solution to. Smaller problems are always easier to fix, smaller questions are always easier to answer. Try dividing the problem until only obvious questions with obvious answers appear. If we do that to our "what about storage?" problem starts looking like:

1. Gather baskets and storage crates for holding apples.
   - // What size do we need? **We may have an equipment sub-problem.**
   - // Who sells baskets and crates?
     - // Do they sell the size we need?
   - // What size fits best in the truck? Truck... what truck? **This is probably it's own big "Truck" sub-problem.**
2. Get apples from trees using baskets as temporary storage.
   - // Which apples are we allowed to pick? **We have a small "Orchard" problem.**
     - // Of those apples, which are the best apples to pick?
   - // How to we get to apples we can't reach?
     - // Do we need a ladder or a machine of some sort? **Yeah, we have a small "Equipment" sub-problem.**
3. Transfer apples from baskets to storage crates in truck.
   - // Oh yeah... Where do we get a truck? Gas? **This is part of that big "Truck" sub-problem.**
   - // If we _assume we've solved our "Truck" sub-problem_ this is pretty much complete. We'll only have one step:
     - Park the truck nearby and pour apples from baskets to crates.
4. Transfer crates of apples to market with truck.
   - // Where is the market, exactly?
   - // Oh, wait... did we get a stall at the market?
     - // Okay, **this whole "Market" thing is obviously it's own big sub-problem.**
5. Transfer apples (_assuming we have them_) from truck (_assuming we have one_) to the market stall (_assuming we have one_) using baskets (_assuming we have them_).
   - // Finally something simple! This is about as small as we can make this step, and we already know the answer.
6. You know what? The baskets are actually a nice, easy way to display our apples.
   - If a basket becomes empty we'll use it to get more apples from the crates in the truck.

If we just answer **all** of those lingering questions and sub-problems we've solved the "apple storage sub-problem". Now there's just the pesky detail of having a pretty big "Truck" and "Market" sub-problem and a smaller "Orchard" and "Equipment" problems to address before we can actually solve our larger "How to Sell Apples" problem. We can find issues where we already have answers like in step #5 in the list above. The problem is: step 5 is based on a lot of assumptions. Thinking of where to start next (to finish solving our problem) can be very helpful. If we think about just the "Orchard" problem (in respect to our other three problems):

 - Any truck we use can go to any orchard (no need to solve the "Truck" problem yet).
 - Any equipment we get should work at any orchard (no need to solve the "Equipment" problem yet).
 - We can sell any orchard's apples at our market stall (no need to solve the market problem). 

In this case it might make sense to solve the "Orchard" problem first since it doesn't require any other problem to be solved first. We can solve our "Market" problem independent of any of our other problems too. Since our crates/ladders/machines _somewhat_ depend on our truck, and vice versa, we might need to keep dividing those problems. Maybe we can only get one size of truck: now we know the maximum size of our crates. Maybe we can only get three kinds of crate: now it doesn't matter what kind of truck we get; at least one type will fit. 

Now we just have to solve our equipment problem. Or do we? Let's just find a truck that will carry ladders **AND** can tow equipment (and we can decide later, if we really have to).

Feeling overwhelmed? Maybe you're just a little...

## 3. Stuck

That's fine. It would be odd not to get stuck at some point. I mean, we're dealing with a pretty massive apple operation with a lot of parts that need to all work together. We can step away for a second, take a breather, grab some tea or coffee and:

### Debug

It's less like spraying pesticides and more like vacuuming out the moths from old mainframe computers so they stop overheating and glitching out. In fact, that's literally where "debugging" comes from. Go through your solution step by step, and see what might be causing an error in your process. It might be something as simple as a missing semicolon or even a pile of dusty moths.

### Reassess

Look at the problem from another perspective. We did just that when we decided to forgo a fancy display at the market and just sell our apples in the baskets they were picked in. It's cheaper, it's charming, it's easier. Sometimes, as much as you might hate to do it, deleting everything and starting over again is the best option. You'll be forced to think about the problem again and see it as brand new. I did this five different times for my 401 entry project for Code Fellows before landing on something where the solution was obvious. It hurts, but it works.

### Research

A former co-worker of mine (also a professor teaching programming at MIT) described our jobs as "Professional Googlers". He wasn't wrong. Having to find a brand new solution to a problem unique to our situation only happened maybe 2-3 times in five years. Your problem, or something incredibly close to it, has almost assuredly already been solved. The hardest part is knowing exactly what to ask for among a mind-boggling amount of information, which brings you right back to "Understanding the Problem", "Planning" and "Dividing". Even then things like this happen to the most expert among us:

![Hopefully Using TAR to Disarm a Bomb](https://explainxkcd.com/wiki/images/9/9d/tar.png)

## 4. Practice

Solving problems helps you solve problems. Find something you like and find challenging and practice it using the steps above. Can you break down the best strategy for solving a crossword, Sudoku, video game, etc? Maybe not at first, but after enough practice you'll forget that you ever knew how fail at it. After playing tic-tac-toe long enough you can figure out that there are only 8 ways to win; and that the game is generally won or lost on the first move. Maybe it's tinkering with a problem you're already solved. What if we wanted to go completely crazy and sell apples **AND** oranges? What would you change about your solution to the apple problem?

It sounds basic, but the better you get at thinking about any challenge and how to overcome it, the better you'll be at some challenge that may look like nothing you've ever seen. Then you're really thinking like a programmer!