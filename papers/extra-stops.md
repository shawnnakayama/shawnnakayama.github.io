---
layout: page
title: "Extra stops and fare per seat in U.S. domestic air travel, 2025–2026"
description: The full technical paper behind "Why do airlines sell you extra stops?"
permalink: /papers/extra-stops/
math: true
---

December 30, 2026. This is the full technical paper. There is also a [short version]({{ '/extra-stops/' | relative_url }}).

## Abstract

Two-stop trips earned U.S. airlines 30% to 37% less fare per seat used than one-stop trips on the same airline and city pair, in every month from July 2025 to September 2026. The evidence is 194 million sampled domestic tickets, matched to monthly data on seats and passengers.

Total fares differed little. The monthly two-stop gap ranged from −\$19.32 to +\$19.04 on typical one-stop fares of \$332 to \$382. It was clearly negative only in May, June and July, and it turns positive in all 15 months when every route counts equally.

Two explanations were tested. If airlines used two-stops to fill empty seats, they should be most common and cheapest in the emptiest months. They were not. If two-stops absorbed overflow from full flights, three predictions should hold in fuller months. One did, and it depends heavily on peak summer.

## 1. Questions

1.  How common are two-stop trips, and how indirect are they?

2.  Do they cost less than one-stops sold by the same airline between the same cities?

3.  Do they use emptier flights?

4.  Under what conditions could selling one pay off for the airline?

## 2. Related work

**Pricing seats across a network.** A connecting passenger takes a seat on every flight of the trip and can displace local passengers when demand is high ([Bratu, 1998](https://dspace.mit.edu/handle/1721.1/68153)). Under bid-price control, an itinerary is accepted only when its fare exceeds the sum of the bid prices for the seats it uses. [Talluri and van Ryzin (1998)](https://business.columbia.edu/sites/default/files-efs/pubfiles/3933/network_revenue_management.pdf) show that this rule is not optimal in general but is asymptotically optimal when capacities and sales volumes are large. Question 4 applies the same logic to a third flight.

**Fares and connections.** [Ennen, Allroggen and Malina (2019)](https://dspace.mit.edu/bitstream/handle/1721.1/121459/ICAT-2019-3_Florian.pdf) model fares, costs and willingness to pay for nonstop and connecting trips, using 2011 data. They estimate that travelers would pay about \$140 to avoid a stopover. They do not report separate results for two-stops.

**Itinerary choice.** [Coldren and Koppelman (2005)](https://ideas.repec.org/a/eee/transa/v39y2005i4p345-365.html) treat double connections as a distinct level of service when modeling itinerary shares.

**Inference with shared exposure.** [Adão, Kolesár and Morales (2019)](https://arxiv.org/pdf/1806.07928v5.pdf) show that standard errors can be far too small when many observations are exposed to the same underlying shocks. City pairs that share flights raise the same problem (section 4.3).

This review is brief and does not establish that the comparison here is new.

## 3. Data and definitions

### 3.1 Sources

**Tickets** come from the DB1C O&D Product file published by the Bureau of Transportation Statistics (BTS). It is a 40% sample of airline tickets, with every airport, airline and layover on the ticket, the total paid and the tax portion. All 15 months available on December 30, 2026 are used: 193,977,326 tickets.

**Seats and passengers** come from T-100 Domestic Segment (U.S. Carriers), limited to scheduled passenger service (class F). Load factor is passengers divided by seats, by operating airline and route for each month.

### 3.2 What counts as a trip

The unit is one direction of travel, bounded by the survey’s newer trip-break field (TripBk19_8). A **one-stop** has two flights and a **two-stop** has three. A direction is kept when it has:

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

Both approaches were tested on 400 sets of randomly generated load factors with no true gap. A valid 95% interval should give a false alarm about 5% of the time.

| Independent unit           | False alarm rate |
|----------------------------|------------------|
| City pairs                 | 50%              |
| Airline routes (used here) | 4.5%             |

The change was made before the real load factor results were seen.

### 4.4 Fare per seat

With F as the typical one-stop fare, the drop in fare per seat used is:

$$1 - \frac{(F + \widehat{\beta})/3}{F/2}$$

If both trips cost the same, this equals one third by arithmetic. The empirical content is that fares stay close enough to equal for the drop to remain between 30% and 37%.

### 4.5 Order of decisions

The sample, main estimate and checks were written into the code before fares were opened. This was not a formal preregistration. Sections 5 and 6 label results that came from exploring the data.

## 5. Results

### 5.1 Two-stops are rare and mostly direct

Two-stops were 2.3% of connecting trips over the 15 months, about 1 in 43. The monthly rate ranged from 2.01 to 2.58 per 100 one-stops.

In May 2026, the median two-stop in comparable groups flew 1.15 times the straight-line distance, against 1.05 for one-stops. Within groups, a two-stop added about 240 miles.

### 5.2 Fares are close, and the sign changes with the season

The gap is negative with a 95% interval below zero in four months and positive with an interval above zero in eight. Clustering by origin city widens the intervals. September and December 2025 then include zero, leaving six positive months.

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

The checks show how much the answer depends on the comparison. Averages below are simple means of the 15 monthly estimates.

| Version                             | Average gap | Monthly range        | Months clearly below zero | Months clearly above zero |
|-------------------------------------|-------------|----------------------|---------------------------|---------------------------|
| Natural weights (main result)       | +\$2.81     | −\$19.32 to +\$19.04 | 4                         | 8                         |
| Equal weights                       | +\$17.14    | +\$1.19 to +\$28.55  | 0                         | 13                        |
| Same purchase window                | −\$8.52     | −\$29.32 to +\$7.57  | 8                         | 2                         |
| Top 1% of fares removed             | +\$3.54     | −\$16.90 to +\$17.81 | 4                         | 8                         |
| Round trips, per two-stop direction | −\$7.55     | −\$42.34 to +\$12.18 | 7                         | 4                         |
| Trips of 2,500+ miles               | −\$17.11    | −\$54.05 to +\$7.89  | 8                         | 0                         |
| Trips under 2,000 miles             | +\$19.16    | +\$8.50 to +\$31.64  | 0                         | 15                        |

Three patterns stand out:

- **Weighting changes the sign.** Equal weights give a positive gap in all 15 months. In May 2026, 58% of groups held a single two-stop ticket, and a few had very high fares.

- **Booking time matters.** Two-stops are bought late more often. Comparing tickets from the same purchase window lowers the gap in every month.

- **Distance matters.** The gap was lower on trips of 2,500 miles or more than on trips under 2,000 miles in all 15 months. The pattern was found in May 2026 and then checked in the other months.

### 5.3 Two-stop flights are slightly emptier, mostly because of short hops

Two-stops used flights that were 1.1 to 3.1 points emptier, with intervals below zero in every month. Short flights run emptier in general. Measured against flights of similar length, the average gap shrinks from −2.1 to −0.5 points, and its interval stays below zero in only 8 of 15 months.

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

The extra room is at the ends of the trip. On average, first, middle and last flights were 78.8%, 82.6% and 78.2% full, and the middle flight was the fullest in every month. The fullest flight on a two-stop was no emptier than the fullest on a one-stop: no month’s interval excluded zero. That measure leans against finding a negative gap, because three flights give more chances of a full one.

Airlines differ. Southwest and American had negative load factor gaps in every month with intervals excluding zero. Delta had none.

### 5.4 The first stop costs more per seat than the second

As a benchmark, the same method compares one-stops with nonstops. One-stops averaged \$22 less, with intervals below zero in 11 of 15 months, and \$37 less within the same purchase window. Equal weights again reverse the sign, to \$14 more.

Some airlines sold all three trip types on the same route, about 650 airline and route combinations a month. Averages there were:

| Trip     | Average fare | Fare per seat used | Drop from the previous row |
|----------|--------------|--------------------|----------------------------|
| Nonstop  | \$342        | \$342              | n/a                        |
| One-stop | \$289        | \$144              | 58%                        |
| Two-stop | \$289        | \$96               | 33%                        |

## 6. Two explanations, tested

### 6.1 Empty seats

The starting hypothesis was that airlines sell two-stops when flights have spare room. It predicts more two-stops, and relatively cheaper ones, in emptier months. The prediction was set after May 2026 and before February and July were analyzed.

The data point the other way on price. January 2026 had the lowest share of seats filled (74.2%) and the largest positive gap (+\$19.04). How common two-stops were had no clear relationship with fullness.

### 6.2 Overflow

February, May and July 2026 suggested the reverse: two-stops might absorb passengers when one-stops fill up. Because those months produced the idea, they were excluded from its test. Three predictions were fixed before the other 12 months were compared, using rank correlation with the monthly share of seats filled.

| Prediction for fuller months                | Rank correlation | p-value | Supported?       |
|---------------------------------------------|------------------|---------|------------------|
| Two-stops are more common                   | +0.17            | 0.59    | No               |
| The same, without Southwest                 | +0.14            | 0.67    | No               |
| Two-stops are cheaper relative to one-stops | −0.64            | 0.03    | Yes, but fragile |

![Scatter plot of 15 months. The two-stop fare gap falls from about +$19 when 74% of seats are filled to about −$19 when 83% are filled.]({{ '/images/fares-vs-fullness.png' | relative_url }})

*DB1C one-way tickets and T-100 class F, July 2025 to September 2026.*

The third result depends on peak summer. Without July 2025 and June 2026, the correlation falls to −0.39 (p = 0.26). Neighboring months are also alike, so these p-values are somewhat too small.

One exploratory result does fit overflow. Within months, two-stops can be compared across routes with fuller and emptier one-stops, holding airline and distance fixed. That link was negative in quiet months and positive in busy ones (rank correlation with seats filled +0.62 across the 12 new months, p = 0.04). It was not among the planned tests, so it needs fresh data.

### 6.3 Season or trend?

July, August and September appear in both years with similar gaps: −\$18 and −\$11, \$0 and −\$3, +\$8 and +\$13. That favors a seasonal pattern over a one-time trend, though three repeated months are thin evidence.

Southwest is an exception to stability. Between those three months of 2025 and 2026, its rate rose from about 2.0 to 3.0 two-stops per 100 one-stops. For all other airlines combined it fell from about 2.5 to 2.2. The data do not show why.

## 7. When could a two-stop pay off?

The answer depends on what the passenger would otherwise have done. Let c be the added cost of carrying the passenger, and v the value of a seat, meaning what it would otherwise have earned.

**The passenger would have taken the airline’s own one-stop.** With equal fares, the two-stop is better only if:

$$2\text{ }v_{1} > 3\text{ }v_{2} + c$$

A seat on the one-stop’s flights must be worth more than 1.5 times a seat on the two-stop’s flights. Average load factor gaps of one to three points make that unlikely on a typical day. It is plausible when the one-stop is nearly sold out.

**The passenger would have been lost.** The two-stop pays when its fare covers c plus three seats. At the fares observed, that means an average seat value below about \$85 to \$125, for c between \$0 and \$80. That range for c is an assumption, not an estimate.

The data cannot show which case is more common.

## 8. Limitations

- **Purchases, not offers.** Sold-out options are invisible, so availability cannot be separated from choice.

- **Selected routes.** Fare comparisons cover only city pairs where both trip types were bought.

- **Monthly load factors.** They hide variation by day and flight. Each trip is matched to the month it was reported, so later return flights may be mismatched.

- **Missing fields.** The files used have no cabin class or ancillary fees. Awards are inferred from near-zero fares.

- **Coverage.** An outside analysis finds that some airlines report fewer passengers in this survey than they carry, including Alaska and Southwest ([DWU Consulting, 2026](https://dwuconsulting.com/reports/db1c/2026-09)). Comparisons between airlines need care.

- **Time.** Fifteen months contain one full seasonal cycle. Spirit stopped flying in May 2026.

- **Association, not cause.** Passengers on one-stops and two-stops may differ in ways the data do not record.

## 9. Conclusion

Selling a third flight brings in roughly the same fare as selling two, so fare per seat falls by about a third. That result holds in every month. Neither empty seats nor overflow, as tested here, explains when two-stops are sold. The most defensible reading is conditional: a two-stop is hard to justify against an available one-stop and easy to justify against a lost customer.

## Reproducibility

The analysis is in Python, using PyArrow and NumPy. Both data sources are public. download_months.py lists the exact BTS releases used, and the README gives the steps. Key estimates were checked against separately written calculations and against made-up data with known answers.


## References

- Adão, R., Kolesár, M., & Morales, E. (2019). Shift-share designs: Theory and inference. *Quarterly Journal of Economics*, 134(4), 1949–2010. [Preprint](https://arxiv.org/pdf/1806.07928v5.pdf)

- Bratu, S. (1998). *Network value concept in airline revenue management*. MIT Flight Transportation Laboratory Report R98-2. [Link](https://dspace.mit.edu/handle/1721.1/68153)

- Bureau of Transportation Statistics. *Origin and Destination Survey, DB1C Product file*. [Link](https://www.bts.gov/topics/airlines-and-airports/origin-and-destination-survey-data-product)

- Bureau of Transportation Statistics. *T-100 Domestic Segment (U.S. Carriers)*. [Link](https://www.transtats.bts.gov/Tables.asp?QO_VQ=EED)

- Coldren, G. M., & Koppelman, F. S. (2005). Modeling the competition among air-travel itinerary shares: GEV model development. *Transportation Research Part A*, 39(4), 345–365. [Link](https://ideas.repec.org/a/eee/transa/v39y2005i4p345-365.html)

- DWU Consulting. (2026). *DB1C report, September 2026*. [Link](https://dwuconsulting.com/reports/db1c/2026-09)

- Ennen, D., Allroggen, F., & Malina, R. (2019). *Non-stop versus connecting air services: Airfares, costs, and consumers’ willingness to pay*. MIT ICAT Report 2019-03. [Link](https://dspace.mit.edu/bitstream/handle/1721.1/121459/ICAT-2019-3_Florian.pdf)

- Talluri, K., & van Ryzin, G. (1998). An analysis of bid-price controls for network revenue management. *Management Science*, 44(11), 1577–1593. [Link](https://business.columbia.edu/sites/default/files-efs/pubfiles/3933/network_revenue_management.pdf)
