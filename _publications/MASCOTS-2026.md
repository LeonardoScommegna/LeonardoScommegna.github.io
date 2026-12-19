---
title: "Time-to-Consistency in Saga Transactions: An Analytical Model and Empirical Validation"
authors: " L. Scommegna, T. Botarelli, E. Vicario"
collection: publications
venue-type: "conference"
date: "2026-10-20"
venue: 'International Symposium on Modeling, Analysis and Simulation of Computer and Telecommunication System (MASCOTS)'
paper-id: "MASCOTS-2026"
pdf: "/papers/MASCOTS-2026.pdf"
github: "https://github.com/STLab-UniFI/MASCOTS-2026-SAGA-rep-pkg"
doi: ""
abstract: |
  Microservice architectures increasingly rely on the Saga pattern to manage distributed transactions under eventual consistency, exchanging ACID rigidity for higher availability. While mature orchestration and choreography frameworks support Saga implementations, literature and practitioner guidelines focus almost exclusively on whether eventual consistency is reached, leaving how long it takes largely unaddressed. However, topology critically affects how long a transaction needs to converge through either completion or compensation, with direct consequences on performance and user experience, and still lacks structured evaluation.
  This paper introduces an analytical method to compute the probability distribution of the time-to-consistency of Saga-based transactions, modeling the transaction topology together with per-service operational metrics such as completion, failure, and compensation times, failure probabilities, and dependency constraints. We validate the method empirically by deploying real Saga-based microservices on a Kubernetes cluster and comparing predicted distributions against observed metrics. To assess whether the model remains accurate as the architecture evolves, we apply elementary refactoring heuristics that modify the transaction topology, redeploy the resulting variants, and compare the predictions of the model against the new empirical measurements. Results confirm that the model accurately predicts observed distributions and continues to reproduce real behavior across topological changes, establishing it as a reliable instrument for reasoning about time-to-consistency at design time. These findings suggest that topology-aware design is itself a first-class performance lever for resilient microservice workflows.

bibtex: |
  @inproceedings{scommegna2026Consistency,
    title={Time-to-Consistency in Saga Transactions: An Analytical Model and Empirical Validation},
    author={Scommegna, Leonardo and Botarelli, Tommaso and Vicario, Enrico},
    booktitle={2026 International Symposium on Modeling, Analysis and Simulation of Computer and Telecommunication System (MASCOTS)},
    year={2026},
    organization={IEEE}
  }
---

