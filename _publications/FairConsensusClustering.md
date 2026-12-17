---
title: "Towards Fair Representation: Clustering and Consensus"
collection: publications
category: conferences
# excerpt: 'This paper is about the number 1. The number 2 is left for future work.'
date: 2025-06-01
venue: '38th Annual Conference on Learning Theory, COLT 2025'
abbrev: 'COLT'
paperurl: "https://proceedings.mlr.press/v291/chakraborty25a.html"
authors: 
    - Diptarka Chakraborty
    - Kushagra Chatterjee
    - Debarati Das
    - Tien-Long Nguyen
    - Romina Nobahari
arxiv_url: 'https://arxiv.org/abs/2506.08673'
comments: "We study fair consensus clustering and closest fair clustering problems. We provide constant approximation algorithms and prove that these problems are NP-complete."
personal_comments: "My first work with my Ph.D. advisor. Also, my first work that contains a hardness result. Cheers !!!"
talks_by_coauthors:
  "Slide by Kushagra @ COLT 2026": "/files/slidesbycoauthors/COLT 2026 slides.pdf"
  "Recording Kushagra @ COLT 2026": "https://www.youtube.com/watch?v=kvJ2unCwtHA&t=890s"
---
Consensus clustering, a fundamental task in machine learning and data analysis, aims to aggregate multiple input clusterings of a dataset, potentially based on different non-sensitive attributes, into a single clustering that best represents the collective structure of the data. In this work, we study this fundamental problem through the lens of fair clustering, as introduced by Chierichetti et al. [NeurIPS'17], which incorporates the disparate impact doctrine to ensure proportional representation of each protected group in the dataset within every cluster. Our objective is to find a consensus clustering that is not only representative but also fair with respect to specific protected attributes. To the best of our knowledge, we are the first to address this problem and provide a constant-factor approximation.

As part of our investigation, we examine how to minimally modify an existing clustering to enforce fairness -- an essential postprocessing step in many clustering applications that require fair representation. We develop an optimal algorithm for datasets with equal group representation and near-linear time constant factor approximation algorithms for more general scenarios with different proportions of two group sizes. We complement our approximation result by showing that the problem is \texttt{NP}-hard for two unequal-sized groups. Given the fundamental nature of this problem, we believe our results on Closest Fair Clustering could have broader implications for other clustering problems, particularly those for which no prior approximation guarantees exist for their fair variants.