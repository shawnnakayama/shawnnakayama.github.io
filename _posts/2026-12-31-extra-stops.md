---
title: Why do airlines sell you extra stops?
description: Trips with two stops use three seats but cost about the same as trips with one. This post looks at why, using 15 months of U.S. ticket data.
figure: legs.html
---
Happy New Year's Eve! On this last day of 2026, I found it a fitting time for this blog's first post.

If you fly with two stops, you use three seats. If you fly with one, you use two. You'd expect the airline to charge for the difference, or at least to have a good reason not to.

It mostly doesn't charge for it. On the same airline, between the same two cities, in the same month, a two-stop ticket cost about the same as a one-stop.

{% include legs.html %}

The ticket price barely moves between one stop and two, but it now has to cover a third seat. So each seat earns about a third less.

That's mostly arithmetic, and it's a bit unfair. Two-stops use shorter flights, and a seat on a short flight usually isn't worth as much as a seat on a long one. Counted by distance, two-stops earned about 8% less for each mile a seat was used. Even that is mostly because they fly about 10% farther for the same money.

So why would an airline accept it?

## The data

U.S. airlines report a 40% sample of their domestic tickets to the government. This post uses every month available, July 2025 to September 2026, which is 194 million tickets. They're matched to monthly data on how full flights were.

Two-stops are rare, at about 1 in 43 connecting trips. They're also less roundabout than they sound. In May 2026, the typical one flew 15% farther than a straight line, against 5% for a one-stop.

The price gap does move with the season. In January 2026, two-stops cost $19 more than one-stops. In June, they cost $19 less. But typical one-stop fares were $332 to $382, so even the biggest gaps are small.

## Hypothesis one: they're filling empty seats

This was the starting hypothesis. A seat that flies empty earns nothing, so maybe airlines use two-stops to get something for it.

If that were true, two-stops should be cheapest when planes are emptiest. They weren't. January 2026 was the emptiest month, with 74% of seats filled, and it's when two-stops were most expensive compared with one-stops. They weren't reliably more common in empty months either.

Comparing each route with itself points the same way. Two-stops didn't go up when the flights they use were emptier than normal.

Two-stops did use slightly emptier flights, by one to three percentage points. Most of that is because they include more short hops, and short flights run emptier in general.

## Hypothesis two: they catch the overflow

The opposite is also possible. Maybe two-stops are where passengers go when the one-stops fill up.

The first test compared whole months. Three of them had suggested the idea, so they were left out and the other twelve were used. If the hypothesis held, two-stops would be more common in fuller months, with or without Southwest, and cheaper compared with one-stops.

They weren't more common. They were cheaper, but that depends heavily on two peak summer months.

![Scatter plot of 15 months. The two-stop fare gap falls from about +$19 when 74% of seats are filled to about −$19 when 83% are filled.]({{ '/images/fares-vs-fullness.png' | relative_url }})

Take out July 2025 and June 2026, at the bottom right, and the pattern is too weak to rely on.

But 12 national averages are a blunt tool, and they could easily miss something small. The next test compared each route with itself. Does it sell more two-stops when its usual one-stop flights are fuller than normal?

It does, a little. When those flights were 10 percentage points fuller, two-stops went from about 1.7 to about 2.0 of every 100 connecting trips.

But a busy travel season fills planes and sells more of everything, so that alone doesn't prove much. A stricter test compares airlines flying between the same two cities in the same month. If overflow were the reason, two-stops should go up most at the airline whose one-stops filled up most. That pattern wasn't there.

There could still be some overflow in the numbers. Monthly data can't separate that from people just traveling more.

## Hypothesis three: they replace flights that were cut

If an airline drops some of its one-stop flights, maybe it sends people on two-stops instead.

It doesn't look that way. When an airline flew 10% fewer seats on a route's usual one-stop flights, it sold about 14 fewer one-stops for every 100 trips it usually sold. Two-stops barely changed.

## Where they're sold

The three hypotheses are about when two-stops are sold. Where they're sold shows a clearer pattern.

Two-stops are most common on small routes and at small airports. That isn't surprising, because one-stops are too. Most city pairs are too small for a nonstop, so people connect.

The difference is in what else was for sale. For 54% of one-stops, the data show no nonstop on any airline that month. Two-stops are the other way around. For 69% of them, the same airline was also selling a one-stop between the same two cities.

## So why sell them?

For about 18% of two-stops, the data show no nonstop or one-stop on any airline that month. For those, a two-stop may be the only practical way to get there.

For the rest, ticket data can't show the reason. The one-stop may have been sold out, left at a bad time or cost more that day. The records show what people bought in a month, not what they had to choose from.

What it's worth to the airline depends on what you would have done otherwise. If you would have bought its one-stop, it usually earns a bit less from the two-stop, unless the one-stop is nearly sold out and someone else wants those seats more. If you would have flown with someone else or stayed home, the two-stop is easy to justify.

Overall, two-stops did not increase when their own flights were emptier, and their number changed little when one-stop seats were cut. They did increase when one-stops were fuller, but that effect was not statistically significant once airlines were compared between the same two cities in the same month. The next step would be flight schedules, which would show how many workable one-stops there were in the first place.

The [full paper]({{ '/papers/extra-stops/' | relative_url }}) has the method, every monthly number and the checks.
