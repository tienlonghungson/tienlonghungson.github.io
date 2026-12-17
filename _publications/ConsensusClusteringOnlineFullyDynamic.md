---
title: "Consensus Clustering: Online and Fully Dynamic"
collection: publications
category: manuscripts
# excerpt: 'This paper is about the number 1. The number 2 is left for future work.'
date: 2026-12-07
venue: 'Preprint'
authors: 
    - Sk Ruhul Azgor
    - Diptarka Chakraborty
    - Kushagra Chatterjee
    - Debarati Das
    - Tien-Long Nguyen
arxiv_url: "https://arxiv.org/abs/2612.11343"
comments: 'We improve the approximation ratio of Consensus Clustering problem to $1.21$, improving upon the factor $\frac{4}{3}$ from the previous work of Ailon, Charikar, Newman. We also implement this algorithm in the online setting with $O(\log n)$ recourse per vertex, and in the fully dynamic setting with $O(\log^2 n)$ update time'
personal_comments: ""
---
Consensus clustering combines several clusterings of the same data set into a single partition that reflects the groupings shared by the inputs. In the \emph{median partition problem}, the goal is to find a partition that minimizes the total number of pairwise disagreements with the input clusterings. Wakabayashi [Resenhas 1998] showed that computing an exact median partition is NP-hard, and Ailon, Charikar, and Newman [STOC 2005] gave a $4/3$-approximation.

In this work, we study consensus clustering in the online and fully dynamic settings. Our starting point is a new randomized offline algorithm that improves the two-decade-old approximation factor from $4/3$ to $1.21$ and runs in $O(n)$ expected time on $n$ vertices for constant success probability. To maintain this guarantee online, we use the offline algorithm to rebuild candidate partitions at selected arrivals and extend them between rebuilds. For any sequence of $n$ arrivals fixed in advance, we maintain a $1.21$-approximation throughout the sequence with constant probability. At each arrival, we explicitly report the new vertex's cluster label and any changes to previously reported labels. Over the entire sequence of $n$ arrivals, the recourse per vertex is $O(\log n)$, meaning that each vertex's label changes only $O(\log n)$ times.

In the fully dynamic setting, we consider a sequence of $U$ vertex insertions and deletions fixed in advance by an oblivious adversary. We use the decomposition underlying our offline algorithm to rebuild a group of vertices only after sufficiently many changes to its membership. With constant probability, the maintained partition is a $1.21$-approximation after every update in the sequence. The expected amortized time per update is $O(\log^2 U)$. In $O(1)$ worst-case time, we can further report the cluster label of an active vertex or determine whether two active vertices belong to the same cluster.
