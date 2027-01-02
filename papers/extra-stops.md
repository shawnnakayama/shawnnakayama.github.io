---
layout: page
title: "Extra stops and fare per seat in U.S. domestic air travel, 2025–2026"
description: The full technical paper behind "Why do airlines sell you extra stops?"
permalink: /papers/extra-stops/
math: true
---

December 30, 2026. This is the full technical paper. There is also a [short version]({{ '/extra-stops/' | relative_url }}).

*Independent working paper. Not peer reviewed.*

## Abstract

Two-stop trips are about 2% of connecting travel on U.S. airlines, yet each uses three seats where a one-stop uses two. Using 15 months of ticket data, this paper compares what they cost and where they are sold. On the same airline and city pair, two-stops sell for about the same fare as one-stops while flying about 10% farther. There is no good evidence that airlines mainly use them to fill empty seats, absorb overflow or replace cut flights. Like one-stops, they are most common on small routes and at small airports. But while most one-stops are sold where no nonstop appears in the data that month, most two-stops are sold where the same airline also sold a one-stop. Why passengers take them remains open.

## 1. Introduction

A two-stop trip uses three seats where a one-stop uses two. If fares are similar, it earns less per seat.

There are several possible reasons. The extra seats might have gone empty anyway. The one-stops might be full. The airline might have cut flights and be routing people around the gap. Or there may be no better way to get there.

This paper checks each of these with 15 months of U.S. ticket data, July 2025 to September 2026, matched to monthly data on seats and passengers. It asks four questions:

1.  How common are two-stop trips, and how indirect are they?

2.  Do they cost less than one-stops sold by the same airline between the same cities?

3.  Do airlines sell more of them when load factors are low, when one-stops are full, or when one-stop service is cut?

4.  Where are they sold, and what else was for sale there?

Three findings stand out. Fares are about the same. None of the three explanations in question 3 holds up well. And two-stops are relatively more common on small routes and at small airports, as one-stops are, but usually where a one-stop was sold too.

## 2. Related work

A connecting passenger takes a seat on every flight of the trip and can displace local passengers when demand is high ([Bratu, 1998](https://dspace.mit.edu/handle/1721.1/68153)). Under bid-price control, an itinerary is accepted only when its fare exceeds the sum of the bid prices for the seats it uses. [Talluri and van Ryzin (1998)](https://business.columbia.edu/sites/default/files-efs/pubfiles/3933/network_revenue_management.pdf) show that this rule is not optimal in general but is asymptotically optimal when capacities and sales volumes are large. Section 8 applies the same logic to a third flight.

[Ennen, Allroggen and Malina (2019)](https://dspace.mit.edu/bitstream/handle/1721.1/121459/ICAT-2019-3_Florian.pdf) model fares, costs and willingness to pay for nonstop and connecting trips, using 2011 data. They estimate that travelers would pay about \$140 to avoid a stopover. They do not report separate results for two-stops.

[Coldren and Koppelman (2005)](https://ideas.repec.org/a/eee/transa/v39y2005i4p345-365.html) treat double connections as a distinct level of service when modeling itinerary shares.

[Adão, Kolesár and Morales (2019)](https://arxiv.org/pdf/1806.07928v5.pdf) show that standard errors can be far too small when many observations are exposed to the same underlying shocks. City pairs that share flights raise the same problem (section 4.3).

Airlines call passengers lost to full flights spill, and model it as a curve that rises with average load factor, not as a cutoff ([Belobaba, 2006](https://mitocw.ups.edu.ec/courses/aeronautics-and-astronautics/16-75j-airline-management-spring-2006/lecture-notes/lect4b.pdf)). [Swan](https://wctrs-society.com/wp-content/uploads/abstracts/antwerp/V133.pdf) cautions that inferring demand from observed loads is inaccurate.

This review is not systematic.

## 3. Data and definitions

### 3.1 Sources

Tickets come from the DB1C O&D Product file published by the Bureau of Transportation Statistics (BTS). It is a 40% sample of airline tickets, with every airport, airline and layover on the ticket, the total paid and the tax portion. All 15 months available on December 30, 2026 are used: 193,977,326 tickets.

Seats and passengers come from T-100 Domestic Segment (U.S. Carriers), limited to scheduled passenger service (class F). Load factor is passengers divided by seats, by operating airline and route for each month.

### 3.2 Trip definitions

The unit is one direction of travel, bounded by the survey’s newer trip-break field (TripBk19_8), which BTS labels provisional. A **one-stop** has two flights and a **two-stop** has three. A direction is kept when it has:

- no ground leg and no hidden intermediate stop

- one marketing airline throughout

- every layover known and no longer than 6 hours

- different start and end cities

- a ticket issued by the airline that reported it

| Trip type | Directions found | Kept        | Share of all kept |
|-----------|------------------|-------------|-------------------|
| Nonstop   | 230,398,517      | 227,040,250 | 75.2%             |
| One-stop  | 74,193,970       | 73,281,495  | 24.3%             |
| Two-stop  | 1,877,609        | 1,733,898   | 0.6%              |

The filters remove 1.2% of one-stops and 7.7% of two-stops. Trips sold by more than one airline are the largest group of two-stops removed.

### 3.3 Fares

Fares are total price minus tax. The main sample is one-way tickets, because a round-trip fare cannot be split cleanly between directions. Tickets with a pre-tax fare of \$1 or less are treated as awards and dropped, on average 11.3% of one-stops and 10.2% of two-stops. Tickets with zero tax are also dropped.

### 3.4 Comparable groups

A group is one airline, one city pair and one direction in one month. Fare comparisons use only groups with at least one ticket of each type. There are 7,851 to 11,384 a month. Across all months they hold 314,075 two-stop and 5,292,017 one-stop tickets.

About 31% of two-stops are on routes where the same airline sold no one-stop in the sample that month. The fare comparison cannot see those trips. Section 7 looks at them.

## 4. Methods

### 4.1 Fare gap

Within each group *g*, the gap is the mean two-stop fare minus the mean one-stop fare. Groups are combined with weights that reflect how much information each one holds:

$$\widehat{\beta} = \frac{\sum_{g}w_{g}\text{ }({\overline{y}}_{g,2} - {\overline{y}}_{g,1})}{\sum_{g}w_{g}},\qquad w_{g} = \frac{n_{g,1}\text{ }n_{g,2}}{n_{g,1} + n_{g,2}}$$

Here n with subscripts g,1 and g,2 counts a group’s one-stop and two-stop tickets. This is the same as regressing fare on a two-stop indicator with a fixed effect for every group. Standard errors are clustered by city pair, ignoring direction. A more cautious version clusters by origin city.

### 4.2 Load factor gap

Each trip is scored by the average load factor of the flights it used, counting every flight equally. The gap is then estimated as above, using all kept trips and not only one-way tickets. Over 98.7% of trips in each month have every flight matched to T-100.

### 4.3 Uncertainty when trips share flights

Thousands of city pairs use the same flights, so they are not independent evidence about load factors. The gap is a weighted sum of route load factors, where z is a route’s net weight. Airline routes are treated as the independent units, with both directions of a route combined:

$$\widehat{\beta} = \sum_{r}z_{r}L_{r},\qquad {\widehat{SE}}^{2} = \sum_{c}\left( \sum_{r \in c}z_{r}\text{ }(L_{r} - {\overline{L}}_{a(r)}) \right)^{2}$$

L is a route’s load factor, L-bar is the average for its airline, and c is a route pair.

Both approaches were tested on 400 sets of randomly generated load factors with no true gap. A valid 95% interval should give a false positive about 5% of the time.

| Independent unit           | False positive rate |
|----------------------------|------------------|
| City pairs                 | 50%              |
| Airline routes (used here) | 4.5%             |

The change was made before the real load factor results were seen.

This follows the logic of Adão, Kolesár and Morales (2019) but is not their estimator. The simulation draws each route’s load factor independently, so it does not check for shocks shared by flights at the same hub. Section 4.7 does.

### 4.4 Fare per seat and per seat-mile

With F as the typical one-stop fare, the drop in fare per seat used is:

$$1 - \frac{(F + \widehat{\beta})/3}{F/2}$$

If both trips cost the same, this equals one third by arithmetic, so it says little beyond the fact that fares are close. It also values a seat on a short flight the same as one on a long flight.

Fare per seat-mile corrects for distance. With M as the weighted average miles flown on each trip type, the drop is:

$$1 - \frac{(F + \widehat{\beta})/M_{2}}{F/M_{1}}$$

Intervals use the delta method, clustered by city pair. A bootstrap over city pairs gave the same half-width for May 2026 (1.2 points). Neither measure is ideal, and section 5.5 shows that both mostly reflect arithmetic. Per seat understates the difference between short and long flights, and per seat-mile overstates it, because short flights usually cost more per mile to operate.

### 4.5 Order of decisions

The sample, main estimate and checks were written into the code before fares were opened. This was not a formal preregistration.

Several parts came later. Fare per seat-mile was added after the main results were known, in response to an outside critique that the per-seat figure was mostly arithmetic. The route-level overflow test (section 6.3) and the standard cutoffs (section 5.6) were also added later, and the rules for the route-level test were fixed before it was run. The additional tests in section 4.7 were written after the route-level result was seen. Their rules were also fixed before they were run.

The exploratory work came last: the two-stop counts in section 6.4, all of section 7, and appendix B. It was designed after seeing earlier results, so it describes the data and does not test a prediction.

October 2026 has been held back. The predictions for it were written into the code before it was opened, and they will be compared with the actual results in a later version, whether or not they hold.

### 4.6 Route-level overflow test

Each airline, city pair and direction is followed over 15 months. The outcome is two-stops per 100 connecting trips. The explanatory variable is the average load factor of the route’s usual one-stop flights, with the mix of flights held fixed. It rises when more passengers fly, but also when the airline cuts seats.

The model removes each route’s own average and everything common to an airline in a given month. That takes out national seasons and Southwest’s growth:

$$y_{it} = \beta\text{ }x_{it} + \alpha_{i} + \gamma_{a(i)t} + \varepsilon_{it},\qquad x_{it} = \sum_{r}s_{ir}L_{rt}$$

Here s is flight r’s fixed share of route i’s usual one-stop mix, and L is its load factor in month t. Observations are weighted by connecting trips. Standard errors treat flights as the independent units, combining both directions and all months.

Routes need one-stop sales in at least 12 months and at least one two-stop sale. The 58,571 that qualify hold 82% of one-stops and 63% of two-stops. Months with no two-stops are kept. Months where flights making up less than 80% of a route’s usual mix have load factors are left out, and 58,447 routes remain. In 300 runs that gave each flight another flight’s monthly deviations, the test gave false positives 5.3% of the time. Swapping flights at random breaks up any pattern shared by flights at the same hub, so this check cannot detect that problem.

### 4.7 Additional tests

Three tests ask whether the overflow result has another explanation. Each adds something to the model in section 4.6.

The first looks at empty seats. It adds the load factor of the two-stop’s own flights beside that of the one-stop’s flights. Routes need at least 10 two-stops, and a month’s own two-stops are left out of that month’s flight mix, because passengers are more likely to be booked on flights with space.

The second looks at seat cuts, and adds the log of seats flown on the route’s usual one-stop flights. The third looks at demand surges, and adds an effect for every city pair in every month, so that airlines are compared on the same city pair in the same month.

Intervals group flights by hub, meaning the busier airport on each flight, and impose the null, following the logic of Adão, Kolesár and Morales. In simulated networks where flights at the same hub shared shocks and there was no true effect, grouping by airport pair gave false positives 23% to 60% of the time on the main measure. Grouping by hub gave 3% to 4%.

## 5. Results

### 5.1 Frequency and directness

Two-stops were 2.3% of connecting trips over the 15 months, about 1 in 43. The monthly rate ranged from 2.01 to 2.58 per 100 one-stops.

In May 2026, the median two-stop in comparable groups flew 1.15 times the straight-line distance, against 1.05 for one-stops. Within groups, a two-stop added about 240 miles.

### 5.2 Fare gap

The monthly gap ranges from −\$19.32 to +\$19.04, on typical one-stop fares of \$332 to \$382. It is negative with a 95% interval below zero in four months and positive with an interval above zero in eight. Clustering by origin city widens the intervals. September and December 2025 then include zero, leaving six positive months. Table A1 has every month.

The checks show how much the answer depends on the comparison. Averages below are simple means of the 15 monthly estimates.

| Version                             | Average gap | Monthly range        | Months clearly below zero | Months clearly above zero |
|-------------------------------------|-------------|----------------------|---------------------------|---------------------------|
| Natural weights (main result)       | +\$2.81     | −\$19.32 to +\$19.04 | 4                         | 8                         |
| Equal weights                       | +\$17.14    | +\$1.19 to +\$28.55  | 0                         | 13                        |
| Percentage gap (log fares)          | +0.4%       | −5.7% to +6.0%       | 6                         | 8                         |
| Same purchase window                | −\$8.52     | −\$29.32 to +\$7.57  | 8                         | 2                         |
| Top 1% of fares removed             | +\$3.54     | −\$16.90 to +\$17.81 | 4                         | 8                         |
| Round trips, per two-stop direction | −\$7.55     | −\$42.34 to +\$12.18 | 7                         | 4                         |
| Trips of 2,500+ miles               | −\$17.11    | −\$54.05 to +\$7.89  | 8                         | 0                         |
| Trips of 2,000–2,499 miles          | +\$2.86     | −\$17.75 to +\$20.84 | 1                         | 5                         |
| Trips under 2,000 miles             | +\$19.16    | +\$8.50 to +\$31.64  | 0                         | 15                        |

The sign depends on the weighting. Equal weights give a positive gap in all 15 months. In May 2026, 58% of groups held a single two-stop ticket, and a few had very high fares.

It also depends on when tickets were bought. Two-stops are bought late more often: 57% were bought within 21 days of travel, against 49% of one-stops. Comparing tickets from the same purchase window lowers the gap in every month. The survey has only three windows (0 to 21, 22 to 90 and 91 or more days), so this is a rough adjustment.

Distance makes a difference too. The gap was lower on trips of 2,500 miles or more than on trips under 2,000 miles in all 15 months. The pattern was found in May 2026 and then checked in the other months. Appendix B looks at booking time on long trips.

### 5.3 Load factors

Two-stops used flights with load factors 1.1 to 3.1 points lower, with intervals below zero in every month (table A2). Short flights have lower load factors in general. Measured against flights of similar length, the average gap shrinks from −2.1 to −0.5 points, and its interval stays below zero in only 8 of 15 months.

The planned checks agree. The average gap is −1.5 points weighted by distance, −1.4 with every group counted equally, and −2.5 for one-way tickets only. Intervals are below zero in 14, 15 and 15 months.

First and last flights were less full than middle flights. On average, first, middle and last flights were 78.8%, 82.6% and 78.2% full, and the middle flight was the fullest in every month. The highest load factor on a two-stop did not differ clearly from the highest on a one-stop: no month’s interval excluded zero. That measure leans against finding a negative gap, because three flights give more chances of a full one.

Airlines differ. Southwest and American had negative load factor gaps in every month with intervals excluding zero. Delta had none.

### 5.4 Comparison with nonstops

As a benchmark, the same method compares one-stops with nonstops. One-stops averaged \$22 less, with intervals below zero in 11 of 15 months, and \$37 less within the same purchase window. Equal weights reverse the sign, to \$14 more.

Some airlines sold all three trip types on the same route, about 650 airline and route combinations a month. Averages there were:

| Trip     | Average fare | Fare per seat used | Drop from the previous row |
|----------|--------------|--------------------|----------------------------|
| Nonstop  | \$342        | \$342              | n/a                        |
| One-stop | \$289        | \$144              | 58%                        |
| Two-stop | \$289        | \$96               | 33%                        |

On these routes the first stop came with a \$53 discount and the second with none. The \$53 differs from the \$22 above because these are different routes, the ones where two-stops also sell.

The drops per seat are mostly arithmetic. With equal fares they would be 50% and 33%. The per-mile version was not calculated for nonstops.

### 5.5 Distance and fare per mile

Two-stops flew about 10% more miles than one-stops, spread over three flights averaging about 915 miles. One-stop flights averaged about 1,250.

How large the penalty looks depends on how a short flight is valued:

| Measure                                         | Two-stops earned less by |
|-------------------------------------------------|--------------------------|
| Per seat used                                   | about 33%                |
| Per seat, adjusted for flight length            | about 22%                |
| Per seat-mile                                   | 8.3%                     |

The middle row uses a [common rule of thumb](https://mckinsey.com/~/media/mckinsey/industries/travel%20transport%20and%20logistics/our%20insights/a%20better%20approach%20to%20airline%20costs/a-better-approach-to-airline-cost.pdf) that the cost of a seat-mile falls with the square root of flight length. It is a rough calculation from average flight lengths.

The per-mile penalty is 4.3% to 13.1% by month, and its interval excludes zero in every month under both weightings (table A3). If fares had been exactly equal, the extra miles alone would have produced a penalty of about 9.1%. The underlying result is that fares are about the same and two-stops fly farther.

### 5.6 Alternative cutoffs

Several cutoffs in section 3 were set by judgment. The analysis was rerun with more common ones. Layovers were limited to 4 hours, the [usual limit for a U.S. domestic connection](https://www.nerdwallet.com/blog/travel/what-are-layover-stopover-and-open-jaw-flights). Total fares had to be at least \$20, [the usual award cutoff](https://mpra.ub.uni-muenchen.de/119214) in studies of the older ticket survey, although the authors cited argue that \$20 is too high. Total fares also had to be at most \$1 per mile, a [credibility limit used in some studies](https://arxiv.org/pdf/2502.20418).

| Rules           | One-stops cut | Two-stops cut | Average gap | Months clearly below zero | Months clearly above zero | Drop per seat-mile   |
|-----------------|---------------|---------------|-------------|---------------------------|---------------------------|----------------------|
| Original        | 0%            | 0%            | +\$2.81     | 4                         | 8                         | 8.3% (4.4% to 13.2%) |
| 4-hour layovers | 2.0%          | 6.8%          | +\$5.43     | 3                         | 8                         | 7.7% (3.5% to 12.7%) |
| Fare limits     | 1.1%          | 0.3%          | +\$2.60     | 4                         | 7                         | 8.4% (4.6% to 13.3%) |
| All together    | 3.0%          | 7.1%          | +\$5.10     | 3                         | 8                         | 7.7% (3.5% to 12.7%) |

The drop per seat-mile stays clear in all 15 months under every version. Equal weights still give a positive fare gap in every month. The load factor gaps move by less than 0.1 points.

One claim weakens. With all standard rules, May 2026 moves from −\$6.49 to −\$3.41, and its interval includes zero. June and July discounts remain clear. Shorter layovers also raise the average two-stop gap by about \$3.

## 6. Tests of three explanations

### 6.1 Empty seats

The starting hypothesis was that airlines sell two-stops when flights have empty seats. It predicts more two-stops, and relatively cheaper ones, when load factors are lower.

The prediction was first checked by month. It was set after May 2026 and before February and July were analyzed. The data point the other way on price. January 2026 had the lowest share of seats filled (74.2%) and the largest positive gap (+\$19.04). How common two-stops were had no clear relationship with fullness: January tied for the highest rate, but the next four emptiest months were all below average.

The second check is by route. If two-stops filled empty seats, a route would sell more of them when the two-stop’s own flights had lower load factors. The estimate has the opposite sign. Load factors 10 points higher went with 0.73 more two-stops per 100 connecting trips, with an interval of −0.06 to +1.44. The interval excludes an increase of 0.15 or more when load factors are 10 points lower.

### 6.2 Overflow, by month

February, May and July 2026 suggested the reverse: two-stops might absorb passengers when one-stops fill up. Because those months produced the idea, they were excluded from its test. Three predictions were fixed before the other 12 months were compared, using rank correlation with the monthly share of seats filled.

| Prediction for months with higher load factors | Rank correlation | p-value | Supported?       |
|---------------------------------------------|------------------|---------|------------------|
| Two-stops are more common                   | +0.17            | 0.59    | No               |
| The same, without Southwest                 | +0.14            | 0.67    | No               |
| Two-stops are cheaper relative to one-stops | −0.64            | 0.03    | Yes, but fragile |

![Scatter plot of 15 months. The two-stop fare gap falls from about +$19 when 74% of seats are filled to about −$19 when 83% are filled.]({{ '/images/fares-vs-fullness.png' | relative_url }})

*DB1C one-way tickets and T-100 class F, July 2025 to September 2026. Hollow points are the three months used to form the hypothesis.*

The third result depends on peak summer. Without July 2025 and June 2026, the correlation falls to −0.39 (p = 0.26). Neighboring months are also alike, so these p-values are somewhat too small.

A comparison of twelve national averages also has little power. It could miss a small effect, which motivated the next test.

### 6.3 Overflow, by route

Compared with itself, a route sells more two-stops when its usual one-stop flights have higher load factors. The table shows the change in two-stops per 100 connecting trips when those load factors are 10 points higher.

| Version                                    | Change | 95% interval   |
|--------------------------------------------|--------|----------------|
| Main result, weighted by trips             | +0.30  | +0.20 to +0.39 |
| Every route counted equally                | +0.20  | −0.02 to +0.42 |
| Without Southwest                          | +0.35  | +0.23 to +0.46 |
| July–September, 2026 against 2025          | +0.56  | +0.42 to +0.71 |
| 4-hour layovers                            | +0.29  | +0.20 to +0.37 |
| 4-hour layovers, every route equally       | +0.24  | +0.03 to +0.46 |
| Without the most influential flight pair\* | +0.27  | +0.19 to +0.35 |
| Without the 50 most influential\*          | +0.27  | +0.23 to +0.31 |
| Without the three months that suggested the idea\* | +0.28  | +0.18 to +0.38 |
| The same, every route equally\* | +0.21  | −0.02 to +0.45 |

\*Added after the main result was seen.

The main result uses all 15 months, including February, May and July 2026, which first suggested overflow. Leaving them out barely changes the estimate, so the result does not depend on them.

The effect is small. The average is 1.72 per 100, so 10 points means about 17% more two-stops. But a route’s load factor typically moves about 2.7 points, worth 0.08 per 100. Even taken at face value, overflow would explain only a small part of two-stop sales.

Replacing load factor with estimated spill gives the same sign at all three settings tried: +0.63 per 10 points of demand turned away in the main setting, with an interval of +0.50 to +0.76.

The method has a weak point. One flight pair, Alaska’s Fairbanks–Seattle, supplied 28% of the main result’s uncertainty, though the method assumes no flight dominates. The estimate barely changes when the most influential pairs are removed.

The estimate also differs by airline. Estimated separately, also after the main result was seen, the effect is clearest for United (+0.66), smaller for American (+0.27) and Southwest (+0.18), and absent for Delta (+0.01). Alaska’s is large but very uncertain (+0.91). These differences were not formally tested.

The intervals above treat each flight as independent. The ones below allow for shocks shared at a hub, and add the three tests from section 4.7.

| Version                                              | Change | 95% interval, by hub |
|------------------------------------------------------|--------|----------------------|
| Main result                                          | +0.30  | +0.10 to +0.46       |
| Every route counted equally                          | +0.20  | −0.34 to +0.55       |
| Seats held fixed                                     | +0.31  | +0.14 to +0.49       |
| Routes with 10+ two-stops                            | +0.46  | +0.19 to +0.67       |
| The same, beside the two-stop’s own flights          | +0.03  | −0.66 to +0.59       |
| City pairs with two or more airlines                 | +0.29  | +0.12 to +0.44       |
| The same, within the same city pair and month        | −0.12  | −0.42 to +0.18       |

Weighted by trips, the result remains above zero with the wider intervals and with seats held fixed. With every route counted equally, the interval includes zero. The result does not hold up in the other two tests. The load factors of the two-stop’s own flights and the one-stop’s flights rise together (correlation 0.75), so that test cannot separate them. Within the same city pair and month, the effect is no longer distinguishable from zero, and the interval excludes the original +0.30.

With all three controls at once, on only 12,486 routes, the estimate turns negative (−0.94, interval −1.81 to −0.20). The three measures overlap heavily there, so the number should not be read on its own.

A planned test also asked whether two-stops are a larger share on routes where one-stops have higher load factors. In the raw comparison they are, in every month. But longer flights have higher load factors, so distance has to be taken into account. At similar distances the effect averages near zero (+0.07 percentage points per 10 points of load factor), clearly positive in six months and clearly negative in four.

Taken together, two-stops rise when a market is busy, and so do one-stops: with seats held fixed, load factors 10 points higher went with 0.88 more two-stops and 21.6 more one-stops per 100 usual trips. That is consistent with general demand. Overflow that affected every airline in a market at once would look the same, and monthly data cannot separate the two.

### 6.4 Seat cuts

Airlines might sell two-stops to cover for one-stop flights they have cut. When an airline flew 10% fewer seats on a route’s usual one-stop flights, with load factor held fixed, two-stops rose by 0.52 per 100 connecting trips (interval +0.37 to +0.68).

That is a share, and a share rises whenever one-stops fall. Counting trips gives a clearer picture. The table shows the change per 100 of a route’s usual trips when seats fall 10%.

|           | All routes                 | Same city pair and month   |
|-----------|----------------------------|----------------------------|
| One-stops | −13.95 (−15.42 to −12.58)  | −12.26 (−14.91 to −10.21)  |
| Two-stops | +0.06 (−0.01 to +0.12)     | +0.09 (+0.03 to +0.17)     |

One-stops fell sharply and two-stops changed little. For every 100 one-stops lost, fewer than one additional two-stop was sold. There is little sign that two-stops replace lost one-stops.

The model leaves out route-months where over 20% of the usual one-stop flights were not flown, which hold 1.2% of trips. Two-stops were 8.0 per 100 connecting trips in those months, against 4.0 on the same routes in other months.

### 6.5 Seasonal pattern

July, August and September appear in both years with similar gaps: −\$18 and −\$11, \$0 and −\$3, +\$8 and +\$13. That favors a seasonal pattern over a one-time trend, though three repeated months are thin evidence.

Southwest is an exception to stability. Between those three months of 2025 and 2026, its rate rose from about 2.0 to 3.0 two-stops per 100 one-stops. For all other airlines combined it fell from about 2.5 to 2.2. The data do not show why.

## 7. Where two-stops are sold

This section is descriptive and exploratory. “Not sold” means not in this 40% sample, so some trips that did exist are missed, especially on small routes.

### 7.1 Alternatives sold in the same month

For each trip with stops, the table asks whether a trip with fewer stops was sold on the same city pair in the same month.

| A trip with fewer stops was sold by | One-stops | Two-stops |
|-------------------------------------|-----------|-----------|
| The same airline                    | 19.3%     | 68.9%     |
| Only another airline                | 26.4%     | 13.2%     |
| No airline                          | 54.3%     | 17.9%     |

Most one-stops are sold where no nonstop was sold. Two-stops are different: in 69% of cases, the same airline also sold a one-stop that month. Having no one-stop could explain at most about 31% of two-stops.

### 7.2 Route size

Routes are sorted by all trips on all airlines. Sorting uses every other month and the rates use the rest, so that chance does not create a pattern.

| Sampled trips per month on the route | One-stops per 100 nonstops | Two-stops per 100 one-stops | Share of one-stops | Share of two-stops |
|--------------------------------------|----------------------------|-----------------------------|--------------------|--------------------|
| Under 1                              | 1,222                      | 123                         | 0.1%               | 4.2%               |
| 1 to 5                               | 7,153                      | 35                          | 0.6%               | 9.4%               |
| 5 to 20                              | 6,826                      | 12.5                        | 2.9%               | 15.5%              |
| 20 to 100                            | 1,554                      | 5.1                         | 11.6%              | 25.2%              |
| 100 to 500                           | 415                        | 2.1                         | 26.6%              | 23.9%              |
| 500 to 2,000                         | 77                         | 1.2                         | 28.1%              | 14.0%              |
| 2,000 or more                        | 11                         | 0.6                         | 30.2%              | 7.8%               |

Both rates climb as routes get smaller, apart from the very smallest group, which holds almost no nonstops. Routes with fewer than 20 sampled trips a month have under 4% of one-stops but 29% of two-stops.

### 7.3 Airport size

| Smaller airport on the trip (1 = busiest) | One-stops per 100 nonstops | Two-stops per 100 one-stops | Share of one-stops | Share of two-stops |
|-------------------------------------------|----------------------------|-----------------------------|--------------------|--------------------|
| Ranked below 150                          | 137                        | 5.2                         | 17.0%              | 37.6%              |
| Ranked 71–150                             | 88                         | 2.6                         | 40.8%              | 44.1%              |
| Ranked 31–70                              | 30                         | 1.1                         | 32.5%              | 15.1%              |
| Ranked 1–30                               | 7                          | 0.8                         | 9.7%               | 3.2%               |

The airports with the highest two-stop rates include Guam, Kodiak, Nome, Hilo, Binghamton and Bemidji. Trips touching Hawaii or Alaska are 6% of one-stops and 26% of two-stops. Alaska Airlines has the highest rate of the large airlines. Its rate is 8.2 two-stops per 100 connecting trips on trips touching the state of Alaska and 2.3 elsewhere.

### 7.4 Interpretation

One-stops and two-stops follow a similar geographic pattern: both are relatively more common on small routes and at small airports. They differ in the alternatives sold. For 54% of one-stops, no airline sold a nonstop in the sample that month. For 69% of two-stops, the same airline also sold a one-stop.

The data do not show why passengers chose these trips. The one-stop may have been sold out, badly timed or more expensive at that moment. Ticket data show what was bought in a month, not the options available at purchase.

## 8. Conditions under which a two-stop pays off

The answer depends on what the passenger would otherwise have done. Let c be the added cost of carrying the passenger, and v the value of a seat, meaning what it would otherwise have earned.

Suppose the passenger would have taken the airline’s own one-stop. With equal fares, the two-stop is better only if:

$$2\text{ }v_{1} > 3\text{ }v_{2} + c$$

How demanding this is depends on how a seat is valued. If every seat counts the same, seats on the one-stop’s flights must be worth more than 1.5 times as much. If value grows with distance, the two-stop uses only about 10% more seat-miles, so they need to be worth only about 1.1 times as much per mile, plus enough to cover c.

A seat that would have flown empty is worth close to nothing. If the two-stop’s seats would have gone unsold, v₂ is near zero and the two-stop is better for the airline. If the one-stop is close to selling out, v₁ is high and the two-stop can also be better. How often either happens depends on single flights on single days, which monthly load factors cannot show.

Now suppose the passenger would have been lost. The two-stop then pays when its fare covers c plus three seats. At the fares observed, that means an average seat value below about \$85 to \$125, for c between \$0 and \$80. That range for c is an assumption, not an estimate.

## 9. Limitations

The data show purchases, not offers. Sold-out options are invisible, so availability cannot be separated from choice. They also show sales and not schedules: few one-stops sold does not mean few offered. Schedule data would show how many workable connections existed.

Fare comparisons cover only city pairs where both trip types were bought. They miss the 31% of two-stops on routes where the same airline sold no one-stop that month.

Load factors are monthly, which hides variation by day and flight. Each trip is matched to the month it was reported, so later return flights may be mismatched. The survey gives a scheduled month for each flight, which a later version could use.

The files used have no cabin class or ancillary fees. Awards are inferred from near-zero fares, and booking time is known only in three wide windows.

An outside analysis finds that some airlines report fewer passengers in this survey than they carry, including Alaska and Southwest ([DWU Consulting, 2026](https://dwuconsulting.com/reports/db1c/2026-09)), so comparisons between airlines need care.

Fifteen months contain one full seasonal cycle, and Spirit stopped flying in May 2026.

Finally, these are associations and not causes. Passengers on one-stops and two-stops may differ in ways the data do not record.

## 10. Conclusion

A third flight brings in roughly the same fare as two, for about 10% more miles. On routes where one airline sold all three trip types, the first stop came with a discount and the second did not.

The three explanations tested are not well supported. Two-stops do not rise when the load factors of their own flights are lower. Their number changes little when one-stop service is cut. They do rise when one-stop load factors are higher, but so do one-stops, and the effect is no longer distinguishable from zero when airlines are compared on the same city pair in the same month.

Two-stop rates vary more clearly with location. They are highest on small routes, at small airports, and on trips to Hawaii and Alaska. Yet most are sold where the same airline also sold a one-stop, and ticket data cannot show why those passengers took the longer trip. Schedule data could be the next step.

## Reproducibility

The analysis is in Python, using PyArrow and NumPy. Both data sources are public. download_months.py lists the exact BTS ticket releases used, and the README gives the steps. Key estimates were checked against separately written calculations and against made-up data with known answers.

The additional tests are in overflow_tests.py and seat_cuts.py (sections 6.1, 6.3 and 6.4), stops_compared.py and early_and_where.py (section 7), early_and_where.py and long_trip_discount.py (appendix B), and hub_simulation.py (section 4.7).

## Appendix A. Monthly tables

**Table A1. Fares**

| Month    | One-stop fare | Two-stop gap | 95% interval         | Clustered by origin city | Drop in fare per seat |
|----------|---------------|--------------|----------------------|--------------------------|-----------------------|
| Jul 2025 | \$360         | −\$18.06     | −\$23.52 to −\$12.60 | −\$27.71 to −\$8.41      | 37%                   |
| Aug 2025 | \$339         | +\$0.22      | −\$4.96 to +\$5.41   | −\$8.39 to +\$8.84       | 33%                   |
| Sep 2025 | \$332         | +\$7.82      | +\$2.14 to +\$13.50  | −\$2.02 to +\$17.67      | 32%                   |
| Oct 2025 | \$343         | +\$12.71     | +\$7.07 to +\$18.36  | +\$4.49 to +\$20.94      | 31%                   |
| Nov 2025 | \$342         | +\$14.96     | +\$9.18 to +\$20.75  | +\$7.46 to +\$22.46      | 30%                   |
| Dec 2025 | \$350         | +\$5.46      | +\$0.39 to +\$10.54  | −\$2.71 to +\$13.63      | 32%                   |
| Jan 2026 | \$358         | +\$19.04     | +\$13.05 to +\$25.03 | +\$7.38 to +\$30.69      | 30%                   |
| Feb 2026 | \$344         | +\$16.44     | +\$10.41 to +\$22.46 | +\$10.37 to +\$22.50     | 30%                   |
| Mar 2026 | \$366         | +\$11.58     | +\$6.17 to +\$17.00  | +\$2.25 to +\$20.92      | 31%                   |
| Apr 2026 | \$357         | −\$0.99      | −\$6.74 to +\$4.75   | −\$10.29 to +\$8.30      | 34%                   |
| May 2026 | \$358         | −\$6.49      | −\$11.50 to −\$1.48  | −\$12.94 to −\$0.05      | 35%                   |
| Jun 2026 | \$382         | −\$19.32     | −\$24.36 to −\$14.28 | −\$31.28 to −\$7.37      | 37%                   |
| Jul 2026 | \$374         | −\$11.02     | −\$15.42 to −\$6.61  | −\$18.71 to −\$3.33      | 35%                   |
| Aug 2026 | \$361         | −\$2.93      | −\$8.33 to +\$2.48   | −\$13.54 to +\$7.68      | 34%                   |
| Sep 2026 | \$364         | +\$12.78     | +\$7.49 to +\$18.07  | +\$5.11 to +\$20.45      | 31%                   |

**Table A2. Load factors**

| Month    | Seats filled | Two-stops per 100 one-stops | Load factor gap (points) | 95% interval   | Gap versus similar-length flights | 95% interval   |
|----------|--------------|-----------------------------|--------------------------|----------------|-----------------------------------|----------------|
| Jul 2025 | 82.9%        | 2.48                        | −1.90                    | −2.38 to −1.43 | −0.20                             | −0.50 to +0.11 |
| Aug 2025 | 81.4%        | 2.43                        | −2.00                    | −2.47 to −1.52 | −0.32                             | −0.66 to +0.01 |
| Sep 2025 | 78.9%        | 2.21                        | −1.73                    | −2.25 to −1.20 | −0.47                             | −0.91 to −0.04 |
| Oct 2025 | 80.4%        | 2.01                        | −1.52                    | −2.00 to −1.03 | −0.20                             | −0.59 to +0.19 |
| Nov 2025 | 76.3%        | 2.10                        | −1.07                    | −1.58 to −0.56 | +0.44                             | +0.02 to +0.87 |
| Dec 2025 | 79.0%        | 2.53                        | −1.49                    | −1.95 to −1.03 | +0.12                             | −0.22 to +0.46 |
| Jan 2026 | 74.2%        | 2.58                        | −1.68                    | −2.22 to −1.13 | +0.36                             | −0.06 to +0.78 |
| Feb 2026 | 77.0%        | 2.28                        | −1.88                    | −2.41 to −1.34 | −0.44                             | −0.89 to +0.01 |
| Mar 2026 | 79.9%        | 2.29                        | −2.28                    | −2.80 to −1.76 | −0.62                             | −0.99 to −0.25 |
| Apr 2026 | 77.0%        | 2.24                        | −2.57                    | −3.12 to −2.02 | −0.91                             | −1.31 to −0.51 |
| May 2026 | 80.0%        | 2.47                        | −2.30                    | −2.80 to −1.81 | −0.81                             | −1.15 to −0.47 |
| Jun 2026 | 82.6%        | 2.58                        | −2.73                    | −3.19 to −2.26 | −0.87                             | −1.18 to −0.57 |
| Jul 2026 | 82.4%        | 2.58                        | −3.11                    | −3.62 to −2.60 | −1.15                             | −1.52 to −0.78 |
| Aug 2026 | 78.8%        | 2.43                        | −2.89                    | −3.39 to −2.38 | −0.89                             | −1.27 to −0.51 |
| Sep 2026 | 78.1%        | 2.24                        | −2.76                    | −3.31 to −2.20 | −1.30                             | −1.74 to −0.87 |

**Table A3. Fare per seat and per seat-mile**

| Month    | Miles, one-stop | Miles, two-stop | Fare per mile, one-stop | Fare per mile, two-stop | Drop per seat | Drop per seat-mile (95%) | Drop per seat-mile, equal weights (95%) |
|----------|-----------------|-----------------|-------------------------|-------------------------|---------------|--------------------------|-----------------------------------------|
| Jul 2025 | 2,626           | 2,865           | 13.7¢                   | 11.9¢                   | 37%           | 13.0% ± 1.2              | 10.8% ± 1.2                             |
| Aug 2025 | 2,566           | 2,813           | 13.2¢                   | 12.1¢                   | 33%           | 8.7% ± 1.3               | 8.0% ± 1.3                              |
| Sep 2025 | 2,505           | 2,773           | 13.3¢                   | 12.3¢                   | 32%           | 7.5% ± 1.6               | 8.1% ± 1.6                              |
| Oct 2025 | 2,496           | 2,748           | 13.7¢                   | 12.9¢                   | 31%           | 5.8% ± 1.5               | 6.2% ± 1.6                              |
| Nov 2025 | 2,432           | 2,683           | 14.0¢                   | 13.3¢                   | 30%           | 5.4% ± 1.6               | 5.6% ± 1.6                              |
| Dec 2025 | 2,448           | 2,686           | 14.3¢                   | 13.2¢                   | 32%           | 7.4% ± 1.3               | 6.8% ± 1.4                              |
| Jan 2026 | 2,474           | 2,723           | 14.5¢                   | 13.8¢                   | 30%           | 4.3% ± 1.5               | 4.5% ± 1.6                              |
| Feb 2026 | 2,382           | 2,633           | 14.5¢                   | 13.7¢                   | 30%           | 5.2% ± 1.6               | 5.0% ± 1.8                              |
| Mar 2026 | 2,428           | 2,691           | 15.1¢                   | 14.0¢                   | 31%           | 6.9% ± 1.3               | 5.9% ± 1.5                              |
| Apr 2026 | 2,467           | 2,706           | 14.5¢                   | 13.1¢                   | 34%           | 9.1% ± 1.5               | 7.2% ± 1.5                              |
| May 2026 | 2,503           | 2,750           | 14.3¢                   | 12.8¢                   | 35%           | 10.6% ± 1.2              | 8.2% ± 1.3                              |
| Jun 2026 | 2,605           | 2,846           | 14.7¢                   | 12.8¢                   | 37%           | 13.1% ± 1.0              | 10.5% ± 1.2                             |
| Jul 2026 | 2,510           | 2,762           | 14.9¢                   | 13.1¢                   | 35%           | 11.8% ± 1.0              | 9.3% ± 1.3                              |
| Aug 2026 | 2,564           | 2,812           | 14.1¢                   | 12.7¢                   | 34%           | 9.6% ± 1.2               | 7.4% ± 1.2                              |
| Sep 2026 | 2,470           | 2,728           | 14.7¢                   | 13.8¢                   | 31%           | 6.3% ± 1.3               | 5.4% ± 1.4                              |

Mileage averages include award trips, which the fares exclude. Section 5.6 leaves those trips out of the mileage too, so its ranges differ by about 0.1 points. In July 2026, 95 groups are left out because some flights had no mileage.

## Appendix B. Booking time and Hawaii

This appendix is exploratory. Split by booking window, two-stops look cheaper for people who book early:

| Booked before travel | Average gap | Months clearly below zero | Months clearly above zero |
|----------------------|-------------|---------------------------|---------------------------|
| 0–21 days            | +\$1.50     | 3                         | 3                         |
| 22–90 days           | −\$18.97    | 12                        | 0                         |
| 91+ days             | −\$38.11    | 11                        | 0                         |

Early and late buyers may fly different routes, so the next step compares early (22 or more days) with late (0 to 21 days) on the same airline, route and month. The early gap was \$16.79 lower than the late gap (interval −\$26.62 to −\$6.96), and lower in 14 of 15 months. On trips under 2,500 miles the difference was close to zero. On longer trips it depends on the place:

| Trips of 2,500+ miles                | Early gap minus late gap | 95% interval, by origin city |
|--------------------------------------|--------------------------|------------------------------|
| All                                  | −\$33.31                 | −\$47.55 to −\$19.06         |
| Touching Hawaii                      | −\$54.41                 | −\$64.51 to −\$44.31         |
| Touching Alaska                      | −\$24.96                 | −\$42.89 to −\$7.02          |
| Touching Guam, Puerto Rico or another territory | −\$10.11      | −\$24.52 to +\$4.30          |
| Both ends in the lower 48 or DC      | −\$0.43                  | −\$8.27 to +\$7.41           |

No early discount is visible on long trips within the lower 48. A discount appears on trips to Hawaii, and a smaller one on trips to Alaska. The data do not show why. If two-stops are bought later than one-stops within the last 21 days, their late fares would look too high, so the size of the discount is uncertain.

## References

- Adão, R., Kolesár, M., & Morales, E. (2019). Shift-share designs: Theory and inference. *Quarterly Journal of Economics*, 134(4), 1949–2010. [Preprint](https://arxiv.org/pdf/1806.07928v5.pdf)

- Belobaba, P. P. (2006). *Airline demand analysis and spill modeling*. MIT course 16.75J lecture notes. [Link](https://mitocw.ups.edu.ec/courses/aeronautics-and-astronautics/16-75j-airline-management-spring-2006/lecture-notes/lect4b.pdf)

- Bratu, S. (1998). *Network value concept in airline revenue management*. MIT Flight Transportation Laboratory Report R98-2. [Link](https://dspace.mit.edu/handle/1721.1/68153)

- Bureau of Transportation Statistics. *Origin and Destination Survey, DB1C Product file*. [Link](https://www.bts.gov/topics/airlines-and-airports/origin-and-destination-survey-data-product)

- Bureau of Transportation Statistics. *T-100 Domestic Segment (U.S. Carriers)*. [Link](https://www.transtats.bts.gov/Tables.asp?QO_VQ=EED)

- Coldren, G. M., & Koppelman, F. S. (2005). Modeling the competition among air-travel itinerary shares: GEV model development. *Transportation Research Part A*, 39(4), 345–365. [Link](https://ideas.repec.org/a/eee/transa/v39y2005i4p345-365.html)

- DWU Consulting. (2026). *DB1C report, September 2026*. [Link](https://dwuconsulting.com/reports/db1c/2026-09)

- Ennen, D., Allroggen, F., & Malina, R. (2019). *Non-stop versus connecting air services: Airfares, costs, and consumers’ willingness to pay*. MIT ICAT Report 2019-03. [Link](https://dspace.mit.edu/bitstream/handle/1721.1/121459/ICAT-2019-3_Florian.pdf)

- Lawford, S. (2025). *Network effects and incumbent response to entry threats: Empirical evidence from the airline industry*. arXiv 2502.20418. [Link](https://arxiv.org/pdf/2502.20418)

- Luttmann, A., & Ladd, D. (2023). *Loyalty rewards and redemption behavior: Stylized facts for the U.S. airline industry*. MPRA Paper 119214. [Link](https://mpra.ub.uni-muenchen.de/119214)

- McKinsey & Company. *A better approach to airline costs*. [Link](https://mckinsey.com/~/media/mckinsey/industries/travel%20transport%20and%20logistics/our%20insights/a%20better%20approach%20to%20airline%20costs/a-better-approach-to-airline-cost.pdf)

- Swan, W. M. *Spill modeling for airlines*. World Conference on Transport Research. [Link](https://wctrs-society.com/wp-content/uploads/abstracts/antwerp/V133.pdf)

- Talluri, K., & van Ryzin, G. (1998). An analysis of bid-price controls for network revenue management. *Management Science*, 44(11), 1577–1593. [Link](https://business.columbia.edu/sites/default/files-efs/pubfiles/3933/network_revenue_management.pdf)
