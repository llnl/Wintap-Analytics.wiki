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

- [ ] Subcategorize process names by command lines
    - Command lines convey a notion of intention behind running a process.

## Data mapping based on events

- [ ] Processes are their near ancestors
- [ ] Processes are the places on the network they reached out to
- [ ] Processes are the network services they provide
- [ ] Processes are the DLLs they load
    - How good is the fidelity of DLL loading records?
- [ ] Processes are the files they manipulate
- [ ] Processes are the registry keys they manipulate
- [ ] Processes are the elements of their command line (conditioned on process name)

## Further stretch goals and things I would like to explore

- [ ] Computation *chunking* out of process event sequences
- [ ] Mapping short processes by their occurrence schedule
- [ ] Comparing hosts from their process load
