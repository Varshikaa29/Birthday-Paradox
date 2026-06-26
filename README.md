# The Birthday Paradox — Interactive Calculator

**How many people do you need in a room for a 50% chance that two of them share a birthday?**

Most people guess somewhere around 180. The real answer is 23. This project lets you explore why.

---

## What this is

An interactive dashboard built around one of the most counterintuitive results in probability theory. You drag a slider, watch the probability climb in real time, and the maths explains itself through the numbers on screen — no formula memorisation needed.

It was built as part of a portfolio exploring how mathematical concepts can be taught through interaction rather than instruction.

---

## How it works

The probability that at least two people in a room of n people share a birthday is calculated using

```
P(n) = 1 - (365 × 364 × 363 × ... × (365 - n + 1)) / 365ⁿ
```

In plain terms you are calculating the probability that everyone has a different birthday and subtracting from 1. The result climbs surprisingly fast because as you add more people the number of unique pairs grows much faster than the group size itself. With 23 people you already have 253 unique pairs and each pair is an independent chance for a match.

---

## Features

- A guess challenge at the top — you commit to an answer before exploring
- A large animated probability display that changes colour as certainty grows
- A slider from 2 to 70 people with live updates on every drag
- Three stat cards showing group size, probability, and number of unique pairs
- A bar chart of key milestones from 5 people to 70
- An insight paragraph that rewrites itself based on where the slider is
- Key milestones highlighted — 23 people for 50%, 57 people for 99%

---

## What it teaches

- Conditional probability and the complement rule
- Why the number of pairs grows as n(n-1)/2 which is quadratic not linear
- How counterintuitive results in probability arise from our poor intuition about combinations
- The difference between the probability of one specific pair sharing a birthday versus any pair

---

## Built with

Plain HTML, CSS and JavaScript. No libraries or frameworks. Everything runs in the browser with no server needed.

---

## How to run

Download the file and open it in any browser. Or visit the live version at

```
https://varshikaa29.github.io/birthday-paradox/
```

---

## About

Made by Varshika Jain as part of a mathematics education portfolio for CCL, IIT Gandhinagar.

BS Data Science and Applications, IIT Madras

varshikajain2920@gmail.com
