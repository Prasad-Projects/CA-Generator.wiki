Algorithms like CSA need a connections array and the number connections can be in millions even for a city.
We need algorithms in place to generate, store and then parse connections.
With so many connections, storage and retrieval of information becomes a problem. Hence an efficient representation needs to be in place.

The paper designs an algorithm and compares it's space consumption and profile-query time  with existing methods like CSA and Raptor. Since our work is related to CSA, the summary focuses more on the algorithm and it's comparison with CSA.


CSA stores all connections in a single large array, sorted by departure time. For a given query, the connections are scanned starting from the given source station and departure time until the algorithm can be sure that all optimal journeys to the given target station are found.


Consider the time sequence: 
```
6:05, 6:06, 6:07, 7:05, 7:06, 7:07, 8:05, 8:06, 8:07, 9:05, 9:06, 9:07
```
Minimizing the period results in four labels: 
```
6:05-6:07 every 1 min
7:05-7:07 every 1 min
8:05-8:07 every 1 min
9:05-9:07 every 1min
```
This method has tried to compress the time period, but the paper also aims to reduce overall space consumption.
Consider,
```
6:05-9:05 every 60 min
6:06-9:06 every 60 min
6:07-9:07 every 60 min
```
This has only 3 labels, hence minimzing the space consumption as well.

In GTFS, for a periodic bus line, instead of explicitly
specifying each trip at each time of the day, one can also
specify only the schedule of the first trip together with a
period and a time range.

But the above method might not be the best way to compress the data. 

The paper(Frequency-Based Search for Public Transit) suggests an algorithm. We start with the smallest departure **t1** and search for the longest arithmetic progression (AP) in **T** starting with **t1**. We add this AP to our solution and mark all elements covered by the AP. Then we repeat this approach with the next unmarked element **ti≥2** as start time. We do not exclude already marked elements from the set but do not allow them as suffix of a new AP and give preference to the AP which covers most unmarked elements.

Take for example
```
T = {3 , 5 , 7 , 10 , 15 , 17 , 19 , 20 , 23 , 24 , 30 , 31 , 40 , 50 , 60 }
```
The above algorithm would produce five APs
```
{3 , 10 , 17 , 24 , 31 },
{5 , 10 , 15 , 20 },
{7 , 19 },
{23 , 30 },
{40 , 50 , 60 }
```

### Edge Relaxation:

So given a label **l = ([la, lb], lp, lc)** at node **u ∈ V** and an edge **e = (u, v) ∈ E** with **([ea, eb], ep, ec)**,
the goal is to compute the respective label(s) at node v. We
proceed in five steps (see Figure 3 for an example):
1.Compute **lcm = lcm(lp, ep)** to get the lowest common period.
2. Compute the first relevant start time start at u. If la ≥ ea, it yields **start = la** (if la > eb the edge must no be considered at all). Otherwise if la < ea then start = **la + b(ea − la)/lpc** · lp. If this would result in the start value exceeding lb we reset it to lb.
3. Compute for the first steps = lcm/lp departure times {start, start+lp, · · · , start+(steps−1)·lp} (restricted to values ≤ lb) the explicit edge costs cost and arrival times arr at v. Store these values in a vector V .
4. Scan through V and remove multiple occurring arrival times (of course keeping the one with lowest cost); but be careful, that the last connection is not among the pruned ones (if so, add this single connection manually).
5. For every remaining item in V , create a new label l' at node v, With 
```
l'a = arr
l'b = l'a + [min(lb, eb) - l'a + cost /lcm] * lcm
l'p = lcm
l'c = lc + cost
```
Example:
```
[ 6:45,10:45], p=15min, c=2h30min
[8:05,20:05], p=20min, c=8min
```
We apply the above algorithm on the given data to get the following steps
1. `lcm(15, 20) = 60`
2. `start = 8 : 00`
3. `steps = 60/15 = 4`
4. 
```
dep       arr      cost
8:00 → 8:13, c=13min
8:15 → 8:33, c=18min
8:30 → 8:53, c=23min  // Can be removed
8:45 → 8:53, c= 8min
```
5.
``` 
[8:13,10:13], p=60min, c=2h43min
[8:33,10:33], p=60min, c=2h48min
[8:53,10:53], p=60min, c=2h38min

```
### Label Joining

Two labels `l = ([a, b], p, c)` and `l' = ([a', b'], p', c')`
Join only if if _**c == c'**_

If **p = p'** and  **b + p = a' + k * p ≤ b'**     (for any k)
```
lj = ([a, b'], p, c)
```

If **p = p'** and  **a' = a + p/2** and **b' = b + p/2** 
```
lj = ([a, b'], p/2, c)
```

If **p = p'** and  **a = b** and **b + p' = a'** 
```
lj = ([a, b'], p, c)
```

If **p = p'** and  **a = b** and **b' = a'**  
```
lj = ([a, b'], a' -b , c)
```
### Experimental Evaluations

Train networks compress much better than bus networks, reflecting the better synchronization of departures and arrivals for trains.
The higher the frequency of connections, the higher the compression.
Single departure times lead to lower compression. For these, the algorithm actually leads to more space consumption. 
As a result, the best solution would be an hybrid solution in place, to take care of higher frequency connections as well as single departure connections.

Even after the above caveat, for a longer period of time and a huge number of connections, the number of compressed connections is an order of magnitude smaller than original.

However, there is another consideration alongside the compression. 
Cost of access and queries is as important.
Existing algorithms have been designed to utilize multiple cores as well. But the FREQ as of now has not been designed to utilize multiple cores fully. But this may not be a big disadvantage, as most of the practical scenarios, it is not favourable to utilize all cores fully, also, memory consumption would be higher.
But, we could turn FREQ in an explicitly parallelizable algorithm by splitting the input interval into several time frames, e.g. 0:00-8:00, 8:00-18:00, 18:00-0:00 each valid for all considered operation days (in contrast to the other algorithms using e.g. a core per day)

### Effect on Transfer Pattern

[Paper on Transfer Pattern](https://ad.informatik.uni-freiburg.de/files/transferpatterns.pdf)
The preprocessing time is hence the number of stations in the network (see Table 1) multiplied with the average time for a profile search for a single station in the network. The time taken backtracking is negligible. 

Hub stations are added in TP, to reduce preprocessing time, by checking transfer patterns only between and until hubs. However this increases the query time considerably. However, for sufficiently fast queries, we do not need hub stations as majority of preprocessing time is spent doing a profile query for each station.

### Conclusions

The algorithm is going to be highly efficient for highly synchronized trips, as e.g. Tokyo or Shanghai. The paper however does not take care of delays in the model. One suggestion to incorporate delays is, allow negations in the frequency-labels, so e.g. 

**from 8:00 to 16:00 every 15 minutes but not at 9:30 or not between 10:00 and 11:00**

Such negations could add to an even better compression factor for cases when single departures are missing in long arithmetic progressions.
