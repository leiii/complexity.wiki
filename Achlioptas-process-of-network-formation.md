From: https://www.quora.com/What-is-an-Achlioptas-process-of-network-formation

The paper in question is Explosive Percolation in Random Networks by D. Achlioptas, R.M. D'Souza, and J. Spencer, and it is the primary source for the discussion below [1].

TL;DR: An Achlioptas process is a generalization of a common procedure of forming an Erdös-Rényi (ER) random graph that 
1. adds a rule for choosing amongst a set of candidate links to add to the network and
2. thereby may allow for percolation transitions that differ in character from the transition in the ER model.

### How do Achlioptas processes work?

Suppose we begin with a graph of N isolated nodes and then incrementally build a network from there. In one common procedure for generating an Erdös-Rényi (ER) random graph, we choose two nodes at random and add a link between them. To get an ER random graph where the mean degree is 2r, we simply repeat this procedure until we've added rN links to our network. 

In an Achlioptas process, we instead randomly choose k pairs of nodes. The most common and simplest choice is k=2. With two randomly chosen links in hand, we then use some rule to decide between them. If we make this decision randomly, we would again recover an ER random graph. However, we can also consider a variety of non-random selection rules. Many of these are formulated in terms of the component sizes connected by each proposed link. For example, we can choose to:
* minimize the sum of the component sizes connected by the links (a.k.a. a **sum rule** [加法法则]).
* minimize the product of the component sizes connected by the links (a.k.a. a **product rule** [乘积法则]).
* choose the first randomly selected pair if it connects two components of size K or smaller, otherwise choose the second randomly selected pair (a.k.a. a **bounded-size rule** ).

### Percolation in Achlioptas processes

In the ER random graph procedure, r=1/2 is a special point, corresponding to a percolation phase transition. For r<1/2, the largest connected component of the network includes a vanishingly small fraction of the total number of nodes as N→∞; in particular, the size of the largest component scales logarithmically with N. Exactly at r=1/2, the size of the largest component scales like $N^{2/3}$ [2]. For r>1/2, the largest component becomes macroscopically large, occupying a finite fraction of nodes as N→∞. Specifically, the fraction varies like 4δ for r=1/2+δ and small δ. There is no discontinuous jump of the fraction at the transition, so the percolation transition is "second order" in traditional statistical physics nomenclature.

Researchers have looked to Achlioptas processes to determine whether introducing choice (i.e., the selection rule) can fundamentally change the character of the percolation transition. Before the work of Achliotpas et al., there was apparently already evidence that bounded-size rules always give rise to continuous, second-order transitions, as in the ER model [3]. However, in 2009, Achliotpas et al. reported numerical evidence that the product rule results in a first-order phase transition, with an apparently discontinuous jump of the fraction of nodes in the giant component. This is "explosive percolation" that they refer to in their title. Here's a figure from their paper which compares component fraction C/N in ER network generation to Achlioptas processes with a bounded-size rule with K=1 (labeled BF) and with the product rule (labeled PR) [1]:

![Explosive Percolation](https://qph.fs.quoracdn.net/main-qimg-4fcb3e88bc423fb17e6354555d7b341b)

It's worth noting that both the bounded-size rule and product rule attempt to suppress the formation of large components, so it's unsurprising that the transitions in these models are shifted to r>1/2. The more interesting question is whether there's a true discontinuity in the N→∞ limit.

In 2011, Riordan and Warnke published a proof that the transition in the process considered by Achlioptas et al. actually must be continuous in N→∞ limit [4]. The numerical results above are, therefore, misleading due to finite-size effects. Very recently, Waagen and D'Souza have put out a preprint identifying a process that recovers discontinuity by allowing the size of the candidate set of randomly chosen links to grow with system size [5]. I haven't had the chance to read either of these papers yet, but it seems like Achlioptas processes and their generalizations constitute an active area of study where researchers are probing the different types of critical behavior that can arise in random graph generation.

* [1] D. Achlioptas, R.M. D'Souza, and J. Spencer. Explosive Percolation in Random Networks. Science. 323: 1453 (2009). [Link](http://science.sciencemag.org/content/323/5920/1453)
* [2] E. Ben-Naim, P. L. Krapivsky, and S. Redner. Fundamental Kinetic Processes. Chapter 10: Complex Networks. [Link](https://physics.bu.edu/~redner/542/book/networks.pdf)
* [3] J. Spencer and N. Wormald. Combinatorica. 27: 587 (2007).
* [4] O. Riordan and L. Warnke. [1102.5306] Achlioptas process phase transitions are continuous. [Link](https://arxiv.org/abs/1102.5306)
* [5] A. Waagen and R.M. D'Souza. [1411.4527] Given enough choice, simple local rules percolate discontinuously. [Link](https://arxiv.org/abs/1411.4527)

