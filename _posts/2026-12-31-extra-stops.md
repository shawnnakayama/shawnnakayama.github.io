---
title: Why do airlines sell you extra stops?
description: A trip with two stops uses three seats and costs about the same as a trip with one. I went through 194 million tickets to find out why airlines bother.
figure: legs.html
---

If you fly with two stops, you use three seats. If you fly with one, you use two. You'd expect the airline to charge for the difference, or at least to have a good reason not to.

It mostly doesn't charge for it. On the same airline, between the same two cities, in the same month, a two-stop ticket cost about the same as a one-stop.

{% include legs.html %}

The ticket price barely moves between one stop and two, but it now has to cover a third seat. So each seat earns about a third less.

That part is arithmetic. The question is why an airline would accept it.

## The data

U.S. airlines report a 40% sample of their domestic tickets to the government. I used every month available, July 2025 to September 2026, which is 194 million tickets. I matched them to monthly data on how full flights were.

Two-stops are rare, at about 1 in 43 connecting trips. They're also less roundabout than I pictured. In May 2026, the typical one flew 15% farther than a straight line, against 5% for a one-stop.

The price gap does move with the season. In January 2026, two-stops cost $19 more than one-stops. In June, they cost $19 less. But typical one-stop fares were $332 to $382, so even the biggest gaps are small.

## Guess one: they're filling empty seats

This was my starting theory. A seat that flies empty earns nothing, so maybe airlines use two-stops to get something for it.

If that were true, two-stops should be most common and cheapest when planes are emptiest. They weren't. January 2026 was the emptiest month, with 74% of seats filled, and it's when two-stops were most expensive compared with one-stops.

Two-stops did use slightly emptier flights, by one to three percentage points. Most of that is because they include more short hops, and short flights run emptier in general.

## Guess two: they catch the overflow

Then I tried the opposite. Maybe two-stops are where passengers go when the one-stops fill up.

Three months had given me this idea, so I left them out and tested it on the other twelve. I expected two-stops to be more common in fuller months, with or without Southwest, and cheaper compared with one-stops.

They weren't more common. They were cheaper, but that depends heavily on two peak summer months.

![Scatter plot of 15 months. The two-stop fare gap falls from about +$19 when 74% of seats are filled to about −$19 when 83% are filled.]({{ '/images/fares-vs-fullness.png' | relative_url }})

Take out July 2025 and June 2026, at the bottom right, and the pattern is too weak to rely on.

## So why sell them?

Neither guess explains it. What I'm left with is that it depends on what you would have done otherwise.

**You would have bought the same airline's one-stop.** Then the two-stop is usually a bad trade for the airline. It gives up three seats for the price of two. That only makes sense if the seats on the one-stop are worth over 1.5 times as much, which is plausible when it's nearly sold out.

**You would have flown with someone else, or stayed home.** Then the two-stop is easy to justify. By my rough estimate, it pays off when the seats would otherwise have earned less than about $85 to $125 each.

I can't tell which case is more common. The data shows what people bought, not what they were offered, so I can't see when a one-stop had already sold out.

## What to be careful about

- The match is by month, so it can't see how full a particular flight was on a particular day.
- Prices are compared only where people bought both kinds of ticket.
- The size and direction of the price gap depend on how you average. If every route counts equally, two-stops cost more in all 15 months.
- People who buy two-stops may differ in ways the data doesn't record.

The [full paper]({{ '/papers/extra-stops/' | relative_url }}) has the method, every monthly number and the checks.

