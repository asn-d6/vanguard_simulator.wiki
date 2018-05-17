# Introduction

We are trying to figure out the right topology for [the vanguard project](https://github.com/mikeperry-tor/vanguards). We are trying to do that by optimizing the tradeoff of performance benefits against the security guarantees.

Please read the proposal from [#25544](https://trac.torproject.org/projects/tor/ticket/25544) for more details on the design, threat model and rationale of vanguards.

With regards to _performance_, the more guards we have in each layer, the better performance we get, because we get more path options and our CBT feature will select the best paths out of all the possible options.

With regards to _security_, the less guards we havem the better we are off, because we get less chance for Sybil attacks and also expose ourselves less to the network.

# How the simulator works

This project roughly implements and simulates [Tor proposal
247](https://gitweb.torproject.org/torspec.git/tree/proposals/247-hs-guard-discovery.txt)
in an attempt to analyze the security properties of vanguards and optimize
their parameters.

Each vanguard simulation is basically a game between a Tor client and an
adversary. Time is kept and it's constantly ticking. The Tor client picks its
vanguards and rotates them over time, while the adversary constantly tries to
compromise the client's guards using Sybil and "pwnage" attacks.

A simulation ends when the adversary wins. The adversary wins when it manages
to compromise the first guard layer of the client, which effectively
deanonymizes the client.

**Sybil attacks** are meant to simulate the attacker controlling some percentage
of the Tor network and eventually becoming the client's guards though the
client's guard rotations. **"Pwnage" attacks** are meant to simulate the attacker
compromising the client's guard nodes directly using software exploits or
coercion attacks.

## Simulation parameters

Through this analysis we are using the following parameters:
- We use a [medium Sybil adversary](https://github.com/asn-d6/vanguard_simulator/blob/master/adversary.py#L15) which has 0.05 probability to have Sybiled any guard chosen by the Tor client.
- We use the [rubberhose pwnage adversary](https://github.com/asn-d6/vanguard_simulator/blob/master/adversary.py#L193) which after it has targetted a given node, it has 50% chance that it will pwn it after 2 to 14 days.

# Our options

We start by considering various L1-L2-L3 topologies. We are pretty sure we want 2 guards on the first guard layer (also see [Tor proposal
291](https://gitweb.torproject.org/torspec.git/tree/proposals/291-two-guard-nodes.txt), so we need to figure out the number of guards in the second and third layer. Based on our analysis, the big contenders right now are  **2-3-6, 2-3-8, 2-4-6, 2-4-8**. 

Let's start by first considering the third guard layer:

## Figuring out the third guard layer (L3)

The third guard layer needs to rotate fast. In particular according to the vanguard proposal, guards on the third layer stick around between 1 hour and 48 hours according to the max(X,X) distribution for an average of 31.5 hours.

This quick rotation speed **forces** the adversary to launch a Sybil attack against L3 because there is not enough time to actually launch a compromise attack. Also our L3 layer is already exposed to the adversary (because it's connected to the non-pinned L4 layer) hence we don't care to hide it from the adversary that much. Our intuition here is to have many guards in the third layer to provide us with more path options and hence better performance.

### 2-3-6 topology

Here is a graph of the time until the first compromise of an L3 guard under the 2-3-6 topology:

![g3 2-3-6](https://raw.githubusercontent.com/asn-d6/vanguard_simulator/analysis/analysis_l3/time_to_g3_2-3-6_medium_rubberhose1_20180517-135033.jpg)

You can see that:
* The adversary instantly compromises a G3 with about _0.26 probability_. That can happen if the adversary succeeds a Sybil attack against the initial six L3 guards (it's the worst case scenario).
* The adversary compromises a G3 with 0.5 probability after about _50 hours_.
* The adversary compromises a G3 with 0.75 probability after about _120 hours_.

And here is a graph of the time until **the first compromise of an L2 guard** under the 2-3-6 topology. This graph shows us the second-order effect of picking the L3 topology, which reflects on how fast the adversary gets to L2. This graph is in principle more important than the previous one because the adversary cares about getting to L2 or L1, and not about getting to L3.

![g2 2-3-6](https://raw.githubusercontent.com/asn-d6/vanguard_simulator/analysis/analysis_l3/time_to_g2_2-3-6_medium_rubberhose1_20180517-134917.jpg)

You can see that:
* The adversary compromises a G2 with 0.25 probability after 90 hours.
* The adversary compromises a G2 with 0.5 probability after 120 hours.
* The adversary compromises a G2 with 0.75 probability after 180 hours.

### 2-3-8 topology

Now let's examine the 2-3-8 topology. Here is a graph of the time until the first compromise of an L3 guard under the 2-3-8 topology:

![g3 2-3-8](https://raw.githubusercontent.com/asn-d6/vanguard_simulator/analysis/analysis_l3/time_to_g3_2-3-8_medium_rubberhose1_20180517-134711.jpg)

You can see that:
* The adversary instantly compromises a G3 with about _0.33 probability_. Compare that with 0.26 prob from 2-3-6.
* The adversary compromises a G3 with 0.5 probability after about _35 hours_. Compare that with 50 hours from 2-3-6.
* The adversary compromises a G3 with 0.75 probability after about _75 hours_. Compare that with 120 hours from 2-3-6.

And here is the graph showing first compromise of an L2 guard under the 2-3-8 topology:

![g2 2-3-8](https://raw.githubusercontent.com/asn-d6/vanguard_simulator/analysis/analysis_l3/time_to_g2_2-3-8_medium_rubberhose1_20180517-134604.jpg)

Even tho the results for G3 compromise were quite different, you can see that the results for G2 compromise are pretty much the same as with the 2-3-6 topology for the same adversary type.

### Conclusion for the third guard layer (L3)

Even though the 2-3-6 topology buys some more time until the L3 layer gets breached, we can see from the L2 graphs that the time to compromise L2 remains pretty much the same against the same adversary. We conclude that we can afford to go with 8 guards on the third layer since it improves performance for not so much loss on the security side.

This means that the two remaining contesting topologies right now are 2-3-8 and 2-4-8.

## Figuring out the second guard layer (L2)

The second guard layer rotates with medium speed, and it's meant to be hard to Sybil but it should also not stick around long enough to allow slow compromise attacks to succeed. In particular, according to the vanguard proposal, guards on the second layer stick around between 1 day and 45 days according to the max(X,X) distribution for an average of 29.5 days.

Let's examine the various topologies we are considering here:

### 2-3-8

Here is another graph of the time until the first compromise of an L2 guard _(aka guard discovery)_ under the 2-3-8 topology:

![g2 2-3-8](https://raw.githubusercontent.com/asn-d6/vanguard_simulator/analysis/analysis_l2/time_to_g2_2-3-8_medium_rubberhose1_20180517-141235.jpg)

You can see that:
* The adversary has 0.14 probability of instantly compromising the L2 layer (worst-case scenario).
* The adversary has 0.5 probability of compromising L2 after 140 hours.
* The adversary has 0.75 probability of compromising L2 after 220 hours.

And here is the graph of time until compromising an L1 guard _(aka complete deanonymization)_ under the same topology and adversary type:

![g1 2-3-8](https://raw.githubusercontent.com/asn-d6/vanguard_simulator/analysis/analysis_l2/time_to_g1_2-3-8_medium_rubberhose1_20180517-143007.jpg)

You can see that:
* The adversary compromises a G1 with 0.25 probability after about _170 hours_.
* The adversary compromises a G1 with 0.5 probability after about _320 hours_.
* The adversary compromises a G1 with 0.75 probability after about _1100 hours_.

These results heavily depend on the kind of compromising adversary we have selected, and for the  case of _rubberhose_ usually G1 gets compromised shortly (within 2 weeks) of the G2 compromise, except for rare cases where the adversary fails to initially compromise G1 and needs to wait for a G1 rotation (that's why we see the explosion to 1100 hours with 0.25 probability).

### 2-4-8

And here is a graph of the time until the first compromise of an L2 guard _(aka guard discovery)_ under the 2-4-8 topology:

![g2 2-4-8](https://raw.githubusercontent.com/asn-d6/vanguard_simulator/analysis/analysis_l2/time_to_g2_2-4-8_medium_rubberhose1_20180517-141438.jpg)

You can see that:
* The adversary has 0.18 probability of instantly Sybiling the L2 guard layer (worst-case censario). That was 0.14 in 2-3-8.
* The adversary has 0.5 probability of compromising the L2 after 120 hours. That was 140 hours in 2-3-8.
* The adversary has 0.75 probability of compromising the L2 after 190 hours. That was 220 hours in 2-3-8.

And here is the graph of time until compromising an L1 guard _(aka complete deanonymization) under the same topology and adversary type:

![g1 2-4-8](https://raw.githubusercontent.com/asn-d6/vanguard_simulator/analysis/analysis_l2/time_to_g1_2-4-8_medium_rubberhose1_20180517-143255.jpg)

You can see that the results for compromising L1 are quite similar to the 2-3-8 case, which again is explained because of how the ''rubberhose1'' adversary works.

### Conclusion for the second guard layer (L2)

We can see that choosing 2-3-8 over 2-4-8 gives us a few more hours of resistance before the L2 gets compromised. That said, the results here heavily depend on the kind of compromising adversary we choose, and they do not seem so different for the ''rubberhose1'' adversary. We should experiment with more adversary types.

We also need to do a more careful performance evaluation of how the performance differs between 2-3-8 and 2-4-8. In terms of the CBT optimization, moving to 2-4-8 gives us 16 additional path selections compared to 2-3-8 which might give a good performance boost.

# Final conclusion

It seems like 2-3-8 and 2-4-8 are the most likely topologies for our vanguard project. We should choose between these two depending on the performance analysis we do. We also need to do further testing with more adversary types.