# Introduction

We are trying to figure out the right topology for [the vanguard project](https://github.com/mikeperry-tor/vanguards). We are trying to do that by optimizing the tradeoff of performance benefits against the security guarantees.

With regards to _performance_, the more guards we have in each layer, the better performance we get, because we get more path options and our CBT feature will select the best paths out of all the possible options.

With regards to _security_, the less guards we havem the better we are off, because we get less chance for Sybil attacks and also expose ourselves less to the network.

See proposal from [#25544](https://trac.torproject.org/projects/tor/ticket/25544) for more details on the threat model and the rationale of vanguards.

# How the simulation works

XXX

# Our options

We start by considering various different L1-L2-L3 topologies. The big bucks right now are between **2-3-6, 2-3-8, 2-4-6, 2-4-8**.

Let's start by first considering the third guard layer:

## Figuring out the third guard layer (L3)

The third guard layer rotates fast. This forces the adversary to launch a Sybil attack against L3 because there is not enough time to actually launch a compromise attack. Also our L3 layer is already exposed to the adversary (because it's connected to the non-pinned L4 layer) hence we don't care to hide it from the adversary that much. Our intuition here is to have many guards in the third layer to provide us with more path options and hence better performance.

### 2-3-6 topology

Here is a graph of the time until the first compromise of an L3 guard under the 2-3-6 topology:

XXX graph

You can see that:
* The adversary instantly compromises a G3 with about _0.26 probability_. That can happen if the adversary succeeds a Sybil attack against the initial 6 L3 guards (it's the worst case scenario).
* The adversary compromises a G3 with 0.5 probability after about _50 hours_.
* The adversary compromises a G3 with 0.75 probability after about _120 hours_.

And here is a graph of the time until **the first compromise of an L2 guard** under the 2-3-6 topology. This graph shows us the second-order effect of picking the L3 topology, which reflects on how fast the adversary gets to L2. This graph is in principle more important than the previous one because the adversary cares about getting to L2 or L1, and not about getting to L3.

XXX graph

You can see that:
* The adversary compromises a G2 with 0.25 probability after 90 hours.
* The adversary compromises a G2 with 0.5 probability after 120 hours.
* The adversary compromises a G2 with 0.75 probability after 180 hours.

### 2-3-8 topology

Here is a graph of the time until the first compromise of an L3 guard under the 2-3-8 topology:

XXX graph 

You can see that:
* The adversary instantly compromises a G3 with about _0.33 probability_. Compare that with 0.26 prob from 2-3-6.
* The adversary compromises a G3 with 0.5 probability after about _35 hours_. Compare that with 50 hours from 2-3-6.
* The adversary compromises a G3 with 0.75 probability after about _75 hours_. Compare that with 120 hours from 2-3-6.

And here is the graph showing first compromise of an L2 guard under the 2-3-8 topology:

XXX graph

You can see that the results here are pretty much the same as with the 2-3-6 topology for the same adversary type.

### Conclusion for the third guard layer (L3)

Even though the 2-3-6 topology buys some more time until the L3 layer gets breached, we can see from the L2 graphs that the time to compromise L2 remains pretty much the same against the same adversary. We conclude that we can afford to go with 8 guards on the third layer since it improves performance for not so much loss on the security side.

## Figuring out the second guard layer (L2)

The second guard layer rotates with medium speed, and it's meant to be hard to Sybil but it should also not stick around long enough to allow multi-month compromise attacks to succeed. XXX specify rotation times

Let's examine the various topologies we are considering here:
XXX specify pwnage adversary types used in the graphs below

### 2-3-8

Here is another graph of the time until the first compromise of an L2 guard _(aka guard discovery)_ under the 2-3-8 topology:
XXX graph

You can see that:
* The adversary has 0.14 probability of instant Sybiling the L2 layer (worst-case scenario).
* The adversary has 0.5 probability of compromising L2 after 140 hours.
* The adversary has 0.75 probability of compromising L2 after 220 hours.

And here is the graph of time until compromising an L1 guard _(aka complete deanonymization) under the same topology and adversary type:

XXX graph

You can see that:
* The adversary compromises a G1 with 0.25 probability after about _170 hours_.
* The adversary compromises a G1 with 0.5 probability after about _320 hours_.
* The adversary compromises a G1 with 0.75 probability after about _1100 hours_.

These results heavily depend on the kind of compromising adversary we have selected, and for the  case of ''rubberhose1'' usually G1 gets compromised shortly (within 2 weeks) of the G2 compromise, except for rare cases where the adversary fails to initialize compromise G1 and needs to wait for a G1 rotation (that's why we see the explosion to 1100 hours with 0.25 probability).

### 2-4-8

And here is a graph of the time until the first compromise of an L2 guard _(aka guard discovery)_ under the 2-4-8 topology:

XXX graph

You can see that:
* The adversary has 0.18 probability of instantly Sybiling the L2 guard layer (worst-case censario).
* The adversary has 0.5 probability of compromising the L2 after 120 hours.
* The adversary has 0.75 probability of compromising the L2 after 190 hours.

And here is the graph of time until compromising an L1 guard _(aka complete deanonymization) under the same topology and adversary type:

XXX graph

You can see that the results for compromising L1 are quite similar to the 2-3-8 case, which again is explained because of the choice of ''rubberhose1'' adversary.

### Conclusion for the second guard layer (L2)

We can see that choosing 2-3-8 over 2-4-8 gives us a few more hours of resistance before the L2 gets compromised. The results here heavily depend on the kind of compromising adversary we choose, and they do not seem so different for the ''rubberhose1'' adversary. We should experiment with more adversary types.

We also need to do a more careful performance evaluation of how the performance differs between 2-3-8 and 2-4-8. In terms of the CBT optimization, moving to 2-4-8 gives us 16 additional path selections compared to 2-3-8 which might give a good performance boost.

# Final conclusion

It seems like 2-3-8 and 2-4-8 are the most likely topologies for our vanguard project. We should choose between these two depending on the performance analysis we do. We also need to do further testing with more adversary types.