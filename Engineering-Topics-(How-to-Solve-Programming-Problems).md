# How to Solve Programming Problems - Notes
*Original Article by John Sonmez - January 8, 2011* - [Link](https://simpleprogrammer.com/solving-problems-breaking-it-down/)

When given a coding problem (especially in an interview) resist the urge to start programming right away. 

According to the author:

> 1. Read the problem completely twice.
> 2. Solve the problem manually with 3 sets of sample data.
> 3. Optimize the manual steps.
> 4. Write the manual steps as comments or pseudo-code.
> 5. Replace the comments or pseudo-code with real code.
> 6. Optimize the real code.
>
> As much as 70% of our time should be spent in steps 1-3.

## 1. Understanding the Problem

If you don't understand the problem you can't solve it. Keep reading the problem until you understand it. If you have to read the problem 3-4 times before you understand it that's fine, but you'll need to really understand it to move on. A good way to know if you truly understand a problem is to try to explain it to someone else. 

## 2. Solve the Problem Manually

Fixing the confusing double negative from the author: "Anything that can be automated can be done manually." Programming is typically just the automation of a manual process, usually done for efficiency. You should solve the problem manually first to figure out how automating the process is beneficial. It is best to write down every step taken (and why you've taken it) to get to a final result to see the steps needed to automate the solution. For example:

*Reverse a string, like "Tacos"*

- Write down the string. In this case "Tacos"
- Start a new word. Use "s" as the first letter (Why? - "s" is the last letter, it goes first.)
- Use "o" as the second letter. (Why? - "o" is the letter before "s", it goes next.)
- Use "c" as the third letter. (Why? - Same as above: it's before the previous letter, it goes next.)
- ...Repeat until out of letters in the string.

## 3. Optimize the Manual Solution

It is easiest to optimize the solution when it is at it's simplest state. Here we want to find out if there's another way to solve the problem easier or if we can cut or simplify some steps. In our previous example, by looking at the 'Why' statements we were obviously using a loop to do a similar action to each letter. We can simplify our steps:

1. Write down "Tacos"
2. Create a new word. Get the last letter of the word.
3. Append that letter to the new word.
4. If there are still letters get the 'next' letter and go back to 3.

If you feel tempted to write code at this point (or the coding solution seems very obvious) you've very likely solved and simplified the problem.

## 4. Write Pseudo-code or Comments

This step might be optional if you have a good handle on the problem or if you've detailed the solution well enough to see a translation to code.

Some pseudo-code for the problem might look like:

```
Our function takes in the origString
NewWord = ""
Reverse loop through origString by character (iterates as CurrentLetter)
  NewWord += origString[CurrentLetter]
Return NewWord
```

This is basically the structure of the code we'll write to solve the problem.

## 5. Replace Pseudo-code and Comments with Real Code

Take each line and replace it with actual code. This should be fairly easy at this point:

```
function reverseIt (origString) {
  let newWord = ""; 
  for (let i = origString.length - 1; i >= 0; i--) {
    newWord += origString[i];
  }
  return newWord;
}
```

If you're struggling you might need to break the problem down to smaller steps. Or you don't know the programming language well enough (and you'll need to study up on a few basics of your chosen language).

## 6. Optimize the Real Code

This might not be necessary, but it's always worth double checking your code to see if further improvements could be made. This is also a good place to make sure your variables have meaningful names. Meaningful names will help the person reviewing your code, or even help you if you've made a mistake.

## Conclusion

This template will help solve algorithm-type problems. It may be hard to believe that spending 70% of your time allotted merely thinking about the problem is helpful. Try practicing with other problems using this process to see that it really works, and to reinforce it in your mind. Sometimes a divide and conquer approach is needed. For larger problems it might be necessary to cut the problem in half, or logical chunks. A good way to know where to divide problems is to see if there's a part of the problem where, if the solution was given to you, would help you solve the rest easily.