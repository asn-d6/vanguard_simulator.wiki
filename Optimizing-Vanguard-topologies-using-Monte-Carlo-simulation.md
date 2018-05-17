# Introduction

We are trying to figure out the right topology for [the vanguard project](https://github.com/mikeperry-tor/vanguards). We are trying to do that by optimizing the tradeoff of performance benefits against the security guarantees.

With regards to _performance_, the more guards we have in each layer, the better performance we get, because we get more path options and our CBT feature will select the best paths out of all the possible options.

With regards to _security_, the less guards we havem the better we are off, because we get less chance for Sybil attacks and also expose ourselves less to the network.

See proposal from [#25544](https://trac.torproject.org/projects/tor/ticket/25544) for more details on the threat model and the rationale of vanguards.

# Our options

We start by considering various different L1-L2-L3 topologies. The big bucks right now are between **2-3-6, 2-3-8, 2-4-6, 2-4-8**.

Let's start by first considering the third guard layer:

## Figuring out the third guard layer (L3)

The third guard layer rotates fast. This forces the adversary to launch a Sybil attack against L3 because there is not enough time to actually launch a compromise attack. Also our L3 layer is already exposed to the adversary (because it's connected to the non-pinned L4 layer) hence we don't care to hide it from the adversary that much. Our intuition here is to have many guards in the third layer to provide us with more path options and hence better performance.