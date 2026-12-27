---
title: Unit disks
date: 2026-12-27
---

I recently watched a [3Blue1Brown video](https://www.youtube.com/watch?v=j2OwxOGwadU) about a math problem he posed, and I found both the problem and the solution really interesting, so I figured I'd make my own post about it.

## The problem

Say your friend makes you a bet. They say they are going to place 10 points wherever they'd like on a [plane](https://en.wikipedia.org/wiki/Euclidean_plane), and your goal is to place [unit circles](https://en.wikipedia.org/wiki/Unit_circle) on the plane such that no two circles overlap and all of the points are inside a circle. If you are able to place the circles effectively, you win and they have to pay you $100. Otherwise, your friend wins, and you have to pay them $100. The question is, can you always guarantee a victory, no matter what pattern they give you?

![An example of a successful unit disks solution. All of the circles are the same (unit) size, some of the circles have multiple points, others only have one, and none of the circles are overlapping.](./assets/unit-disks/successful-unit-disks-solution.svg)

## The solution

The obvious first attempt would be to just brute force a solution for whatever pattern they give you. The problem with this is that it isn't a guarantee, since the space of possible dot configurations is literally infinite. Maybe you can brute force most of the solutions, but given the way your friend has presented this problem, perhaps they have something very clever up their sleeve. With $100 on the line, I think you'd like something a bit more concrete.

It's hard to predict what set of points your friend would pick, or how you'd go about solving this problem for any arbitrary set of 10 points, so let's go on a little walk to clear our heads, and maybe get some inspiration.

> Whenever you're stuck solving a problem in math, there is a time-honored tradition that is sometimes unreasonably helpful. Procrastinate! Distract yourself by answering a completely different question.
>
> — [Grant Sanderson, 3Blue1Brown](https://www.youtube.com/watch?v=j2OwxOGwadU)

### The grocery store

On the walk, you remember that you needed to get some oranges, so you head to the nearest grocery store. The oranges are laid out in a really nice pyramid:

![A nicely arranged pyramid of oranges at a grocery store. Source: [This display of oranges : r/oddlysatisfying](https://www.reddit.com/r/oddlysatisfying/comments/b75dgf/this_display_of_oranges/)](./assets/unit-disks/25r5mrerq5p21.jpg)

While looking at this pyramid, you start thinking about [circle packing](https://en.wikipedia.org/wiki/Circle_packing). If we want to maximise the chances of any point being in a circle, we want the circles to be packed as close together as possible. So how do we do that?

One thought would be to lay the circles out on a square grid:

![Unit circles laid out in a square grid. Not to scale.](./assets/unit-disks/square-circle-packing.svg)

But look at how much space is being wasted in between the circles! Surely we can do better than this.

Indeed, we can, and the solution is something the grocery store has figured out for you right in front of your eyes! You look at the pyramid of oranges and you notice the arrangement they're in. Every sphere has 6 other spheres around it, instead of just 4 as in our square grid. And there's much less space between them too!

![Unit circles laid out in a hexagonal grid. The hexagon surrounding the center circle shows the layout of the hexagonal grid. Not to scale.](./assets/unit-disks/hexagonal-circle-packing.svg)

This is, in fact, the [densest solution for packing circles](https://arxiv.org/abs/1009.4322v1).

Okay, so based on this, how can we find out the probability that a point placed randomly on this grid is going to lie inside one of the circles? Well, looking at that center circle that's been inscribed into a hexagon, we can see that the whole grid is just that shape tiled forever (the diagram only shows a part of it, I couldn't be bothered to draw an infinite grid), so if we can find out the probability for that one shape, we know the probability for the whole grid!

![A circle inscribed into a hexagon. Not to scale.](./assets/unit-disks/hexagon-inscribed-circle.svg)

Finally, time for some math! Since we know that the point is guaranteed to be somewhere inside the hexagon, all we need to find to get the probability of the point being inside the circle is how much of that hexagon the circle takes up, i.e.

$$
\Pr(\text{point inside circle}) = \frac{A_{\text{circle}}}{A_{\text{hexagon}}}
$$

where ${}A_{\text{circle}}{}$ is the area of the circle and ${}A_{\text{hexagon}}{}$ is the area of the hexagon.

We know that the radius of the circle is 1, by definition of it being a _unit_ circle. So the area of the circle is:

$$
A_{\text{circle}} = \pi r^{2} = \pi \times 1^{2} = \pi
$$

The area of the hexagon is a bit trickier, but we can break it down into smaller parts. We know that this is a regular hexagon, meaning all of the sides have equal length. This also means that the 6 triangles that make up this hexagon are equilateral triangles.

![The regular triangles that make up the hexagon, and a blue line that is the radius of the circle and perpendicular to the edge of the hexagon. Not to scale.](./assets/unit-disks/hexagon-triangles.svg)

If we label the side of the triangle ${}x{}$, then the bottom side of the perpendicular triangle is ${}\frac{x}{2}{}$ and the hypotenuse is ${}x{}$. We can then use the Pythagoras theorem to figure out what ${}x{}$ should be:

$$
\begin{aligned}
\left( \frac{x}{2} \right)^{2} + 1^{2} & = x^{2} \\
1 & = x^{2}-\left( \frac{x}{2} \right)^{2} \\
 & = x^{2}-\frac{x^{2}}{4} \\
 & = \frac{4x^{2}-x^{2}}{4} \\
4 & = 4x^{2}-x^{2} \\
 & = 3x^{2} \\
x^{2} & = \frac{4}{3} \\
x & = \frac{2}{\sqrt{ 3 }}
\end{aligned}
$$

Using this, we can figure out the area of one of those triangles:

$$
\begin{aligned}
A_{\text{triangle}} & = \frac{1}{2}\times\text{base}\times\text{height} \\
 & = \frac{1}{2}\times x \times 1 \\
 & = \frac{1}{2}\times \frac{2}{\sqrt{ 3 }} \\
 & = \frac{1}{\sqrt{ 3 }}
\end{aligned}
$$

The area of the hexagon is then just the combined area of 6 of these triangles, so:

$$
\begin{aligned}
A_{\text{hexagon}} & = 6\times A_{\text{triangle}} \\
 & = 6\times \frac{1}{\sqrt{ 3 }} \\
 & = \frac{\sqrt{ 36 }}{\sqrt{ 3 }} \\
 & = \sqrt{ \frac{36}{3} } \\
 & = \sqrt{ 12 }
\end{aligned}
$$

The probability of a point being inside the circle is therefore:

$$
\begin{aligned}
\Pr(\text{point inside circle}) & = \frac{A_{\text{circle}}}{A_{\text{hexagon}}} \\
 & = \frac{\pi}{\sqrt{ 12 }} \\
 & \approx 0.907
\end{aligned}
$$

So over a 90% chance of being inside the circle.

### Expected value

That doesn't seem too useful to us on its own, but it gives us a useful tool we can use shortly: **expected value**.

Expected value (${}\mathbb{E}[X]{}$) is in some ways the weighted average of a probability distribution ${}X{}$. Let's say you're rolling a fair die, and you want to know, on average, what value you should expect to see from this die. You note that each number on the die has an equal chance of showing up, ${}\frac{1}{6}{}$, so you can just multiply each number by its probability to get the expected value:

$$
\begin{aligned}
\mathbb{E}[X] & = \frac{1}{6}\times 1 + \frac{1}{6}\times 2 + \frac{1}{6}\times 3 + \frac{1}{6}\times 4 + \frac{1}{6}\times 5 + \frac{1}{6}\times 6 \\
 &  = \frac{1}{6}+\frac{2}{6}+\frac{3}{6}+\frac{4}{6}+\frac{5}{6}+\frac{6}{6} \\
 &  = \frac{21}{6} \\
 &  = 3.5
\end{aligned}
$$

This doesn't make a lot of sense on its own, since we should expect to see every number equally, not just 3 or 4 as this suggests. However, let's see what happens when we roll 2 dice and take their combined total.

|       | 1   | 2   | 3   | 4   | 5   | 6   |
| ----- | --- | --- | --- | --- | --- | --- |
| **1** | 2   | 3   | 4   | 5   | 6   | 7   |
| **2** | 3   | 4   | 5   | 6   | 7   | 8   |
| **3** | 4   | 5   | 6   | 7   | 8   | 9   |
| **4** | 5   | 6   | 7   | 8   | 9   | 10  |
| **5** | 6   | 7   | 8   | 9   | 10  | 11  |
| **6** | 7   | 8   | 9   | 10  | 11  | 12  |

We can now find the expected value, where ${}X{}$ and ${}Y{}$ are the probability distributions of the two dice:

$$
\begin{aligned}
\mathbb{E}[X+Y] & = 2\times \frac{1}{36} + 3\times \frac{2}{36} + 4\times \frac{3}{36} + 5\times \frac{4}{36} + 6\times \frac{5}{36} \\
  & + 7\times \frac{6}{36} + 8\times \frac{5}{36} + 9\times \frac{4}{36} + 10\times \frac{3}{36} + 11\times \frac{2}{36} + 12\times \frac{1}{36} \\
  & = \frac{2}{36}+\frac{6}{36}+\frac{12}{36}+\frac{20}{36}+\frac{30}{36}+\frac{42}{36}+\frac{40}{36}+\frac{36}{36}+\frac{30}{36}+\frac{22}{36}+\frac{12}{36} \\
  & = \frac{252}{36} \\
  & = 7
\end{aligned}
$$

This version makes more sense. Given how many different combinations result in 7, you would _expect_ the sum of 2 dice to be 7 more often than not. That's pretty much the basic idea behind expectation values.

One other thing is that expectation values are **linear**, meaning that if you have some ${}\mathbb{E}[A+B]{}$, where ${}A+B{}$ is the combined system of two probability distributions (like rolling 2 dice) ${}A{}$ and ${}B{}$, then that can be written down as:

$$
\mathbb{E}[A+B+C+\dots] = \mathbb{E}[A] + \mathbb{E}[B] + \mathbb{E}[C] + \dots
$$

We saw this earlier with our ${}\mathbb{E}[X+Y]{}$ example, where ${}\mathbb{E}[X]{}$ and ${}\mathbb{E}[Y]{}$ were both the expected values of rolling a fair die:

$$
\mathbb{E}[X+Y] = \mathbb{E}[X]+\mathbb{E}[Y] = 3.5+3.5 = 7
$$

This may be a bit surprising, since normally you can't just add a bunch of probabilities together without first ensuring that they're independent from each other. For instance, say you're drawing cards from a deck. What is the probability you pick out two aces? Maybe you start by thinking, there's 4 aces in a deck of 52 cards, so you can just do:

$$
\Pr(\text{2 aces}) = \frac{4}{52}\times \frac{4}{52}
$$

But hang on, once you've drawn an ace, there's both one fewer ace in the deck, as well as one fewer card overall. If we write the first ace as ${}A_{1}{}$ and the second ace as ${}A_{2}{}$:

$$
\begin{matrix}
\Pr(A_{1}\text{ and }A_{2}) & = & \Pr(A_{1}) & \times & \Pr(A_{2}|A_{1}) \\
\text{probability of 2 aces} &  & \text{probability of first ace} &  & \text{probability of second ace given first ace}
\end{matrix}
$$

The probability of the second ace is said to be **dependent** on drawing the first ace. The actual probability is:

$$
\Pr(A_{1}\text{ and }A_{2}) = \frac{4}{52}\times \frac{3}{51} = \frac{3}{221}
$$

Coming back to our pair of dice, what happens if the dice were somehow linked? Let's consider a scenario where each die on its own is fair so it doesn't matter which order you roll them in, but the dice are somehow linked together such that they have an increased probability of rolling the same number, such that when the first die rolls a number ${}n{}$, the second die has a 50% chance of also rolling ${}n{}$, and a 10% chance of rolling anything else. So if the first die rolled a 1, then the second die would be more likely to roll a 1 as well. We get a table of probabilities that looks something like this:

|       | 1   | 2   | 3   | 4   | 5   | 6   |
| ----- | --- | --- | --- | --- | --- | --- |
| **1** | 50% | 10% | 10% | 10% | 10% | 10% |
| **2** | 10% | 50% | 10% | 10% | 10% | 10% |
| **3** | 10% | 10% | 50% | 10% | 10% | 10% |
| **4** | 10% | 10% | 10% | 50% | 10% | 10% |
| **5** | 10% | 10% | 10% | 10% | 50% | 10% |
| **6** | 10% | 10% | 10% | 10% | 10% | 50% |

Now, we can try calculating the expected value again:

$$
\begin{aligned}
\mathbb{E}[X] & = 3.5 \\
\mathbb{E}[Y] & = 3.5 \\
\mathbb{E}[X+Y] & = 2\times \left( \frac{1}{6}\times 50\% \right) + (3+4+5+6+7)\times \left( \frac{1}{6}\times 10\% \right) \\
  & + 4\times \left( \frac{1}{6}\times 50\% \right) + (3+5+6+7+8)\times \left( \frac{1}{6}\times 10\% \right) \\
  & + 6\times \left( \frac{1}{6}\times 50\% \right) + (4+5+7+8+9)\times \left( \frac{1}{6}\times 10\% \right)  \\
  & + 8\times \left( \frac{1}{6}\times 50\% \right) + (5+6+7+9+10)\times \left( \frac{1}{6}\times 10\% \right)  \\
  & + 10\times \left( \frac{1}{6}\times 50\% \right) + (6+7+8+9+11)\times \left( \frac{1}{6}\times 10\% \right)  \\
  & + 12\times \left( \frac{1}{6}\times 50\% \right) + (7+8+9+10+11)\times \left( \frac{1}{6}\times 10\% \right) \\
  & = (2+4+6+8+10+12)\times \frac{1}{12} + (25+29+33+37+41+45)\times \frac{1}{60} \\
  & = 42\times \frac{1}{12} + 210\times \frac{1}{60} \\
  & = 3.5 + 3.5 \\
  & = 7 = \mathbb{E}[X] + \mathbb{E}[Y]
\end{aligned}
$$

Despite our weighted distribution, we still have an expected value equal to the sum of the expected values of the individual distributions. Now that we have this fact, we can go back to looking at the previous problem.

### Back to the problem

We have the probability that, for a hexagonal packing of circles, called a **lattice**, the probablility of a point being inside the circle is 0.907. So for a given set of 10 points and a random lattice position, what is the expected number of points that are inside a circle? We could give each point a value based on if its inside a circle or outside:

$$
S_{n} = \begin{cases}
1 & \text{if inside a circle} \\
0 & \text{if outside a circle}
\end{cases}
$$

Then, we can calculate the expected value for each point:

$$
\mathbb{E}[S_{n}] = 0\times(1-0.907) + 1\times 0.907 = 0.907
$$

Now, using the linearity of expected value, we can find the expected number of points out of 10 inside a circle:

$$
\mathbb{E}[S_{1}+S_{2}+\dots+S_{10}] = \mathbb{E}[S_{1}]+\mathbb{E}[S_{2}]+\dots+\mathbb{E}[S_{10}] = 9.07
$$

So on average, we expect 9.07 points to be inside a circle for a given set of 10 points and a random lattice position. Remember, this is regardless of whether or not the points are correlated or independent of each other, because as we demonstrated earlier, the expected value doesn't care about that at all.

So how does this relate to our original problem? Well, what does it mean that our expected number of points inside a circle is greater than 9? We can reverse the definition of the expectation:

$$
\mathbb{E}[S] = \Pr(\text{10 points in circles})\times 10 + \Pr(\text{9 points in circles})\times 9 + \dots \Pr(\text{0 points in circles})\times 0
$$

This probability can't be greater than 9 unless the ${}\Pr(\text{10 points in circles}){}$ term is greater than 0. Since we know that our probability is very slightly greater than 9, we know that there is guaranteed to be some probability that a random lattice position puts all 10 points inside circles, which means such a position must exist. Since we didn't assume anything about the positions of those 10 points, and we accounted for the fact that they may be correlated, we now know that for any given set of 10 points that our friend sets for us, no matter how hard they try, we can place them within circles, and thus win the bet.

## Conclusion

This was quite a fun problem to work through and see solved. I'll admit that I'm not very good at probability, but seeing a deterministic problem being solved in this probabilistic way gave me a new appreciation for this kind of problem-solving, and working through the math myself for this post gave me some practice with it too. I don't think I would've been able to solve this problem myself so I'm very grateful for the explainer video by 3Blue1Brown. Most of the structure of this post is pretty similar to the video, but all of the wording is my own, and I added a few more details about how probability and expectation value work.

I hope you found this problem and solution as interesting as I did!
