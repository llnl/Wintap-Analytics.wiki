# ACME4 Explore

## Basic data curation

- [ ] Label dry processes: records that refer for processes for which we have no name or no ancestry information.
- [ ] Group process names so they may serve as better labels.
    - I want to work around things like update software whose name are version-tagged.
- [ ] Label agent processes
    - Most folks don't care about the Wintap agent and its subprocesses, nor about the Amazon agent.
- [ ] Coarse task-based labeling
    - Split processes between user-type activity, admin-type activity, machine-driven activity, and stuff I don't know about yet.

## Data mapping based on events

- [ ] Processes are their near ancestors
- [ ] Processes are the places on the network they reached out to
- [ ] Processes are the network services they provide
- [ ] Processes are the DLLs they load
    - How good is the fidelity of DLL loading records?
- [ ] Processes are the files they manipulate
- [ ] Processes are the registry keys they manipulate

## Further stretch goals and things I would like to explore

- [ ] Computation *chunking* out of process event sequences
- [ ] Mapping short processes by their occurrence schedule
- [ ] Comparing hosts from their process load
