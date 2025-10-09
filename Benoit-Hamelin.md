# ACME4 Explore

## Basic data curation

- [X] Label dry processes: records that refer for processes for which we have no name or no ancestry information.
    - Notebook [process-metadata-irregularities.ipynb](../blob/main/2025-acme4-explore/process-metadata-irregularities.ipynb) identifies these dry processes (renamed _dud_ processes), as well as a large number of processes for which no significant _lineage_ (sequence of parent processes) can be tracked.
- [X] Group process names so they may serve as better labels.
    - I want to work around things like update software whose name are version-tagged.
- [X] Label agent processes
    - Most folks don't care about the Wintap agent and its subprocesses, nor about the Amazon agent.
    - Notebook [process-platform-specific.ipynb](../blob/main/2025-acme4-explore/process-platform-specific.ipynb) identifies processes associated to the Wintap agent and the AWS system telemetry capture system.
- [ ] ~Coarse task-based labeling~
    - Split processes between user-type activity, admin-type activity, machine-driven activity, and stuff I don't know about yet.

## Software categorization

- [x] Subcategorize process names by command lines
    - Command lines convey a notion of intention behind running a process.

## Process instance embedding

A process instance is characterized by the events that happened in association to it.
These events themselves involve artifacts that get described in distinct vocabularies.
How do I bring all of this together?

**First off**: engineer categorical features out of each event type.
For a given event, I will count on enumerating a set of categorical features and their respective _weight_.

1. Consider the problem conditioned by command line category.
1. Processes tagged under this category become the _training set_.
1. Gather events associated to the process: processes are bags of the categorical features expressed under these events.
    - This gives me count vectors for each process.
1. Unsupervised information weight transform.
1. Cluster either with EVoC or with the UMAP-HDBSCAN tandem.
    - Since the number of processes for each category is likely small, the latter is likely the best option.
    - These clusters constitute _coherent and explainable_ categories of process instances.
1. Train a supervised information weight transform of the count vectors with labels derived from _these clusters_!
    - Modulates feature weights so as to deal with the mixing of vocabularies. Even if some vocabularies are rarer, their mattering is determined by the subclasses.

The results are a joint embedding of processes from the perspective of everything they do!

Issues:

- Only involves events. This is not a general metric mixing approach. Including non-event vocabularies such as launch origin, command line aspects or process ancestry don't seem fitting.
- While the embedding can be used to induce a similarity notion between software packages or hosts (as bags of processes), it won't mix easily with other representations of these complex objects (e.g. hosts as the bags of their autoruns).

## Further stretch goals and things I would like to explore

- [ ] Computation *chunking* out of process event sequences
- [ ] Mapping short processes by their occurrence schedule
- [ ] Comparing hosts from their process load
