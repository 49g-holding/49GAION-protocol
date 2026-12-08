# The catalogue of Services

This catalogue is version `v0.1.0`, status `draft`. A method catalogue of the 49GAION Library (Standard §3.1, item 1): the Services an `[ORG]AION` commonly needs, by role. A Service is shared running software that does one function for more than one unit: code, not AI, and not a unit (Standard §5.4). How Services work with the parts is in the Operating Protocol (§26).

Sources: `49GAION/DR-0056`.

## The rules every reader keeps

1. **A starting point, never a list to install.** An `[ORG]AION` reads this catalogue by version and takes only the Services its work needs; it starts small (Standard §1.3, item 1). Each `[ORG]AION` keeps its own Services register (Standard §5.4, item 5).
2. **Roles only.** Each row names a role, never a tool, a vendor or a value (Protocol §10, item 5). The tool that does a role is the organisation's own choice, and the outside supplier behind it is a Provider (Standard §5.4, item 7).
3. **One owner each.** The owner a row suggests is the usual one; the organisation names its own, one AIOC for each Service. A row marked *the core* is one of the core's guarded Services: its code runs beside the core, outside the reach of every AI, and changes only on GOV's signature (Standard §1.7, item 13; §4.4, item 11).
4. **No authority.** No Service in this catalogue holds a seat, a label or a grant of its own. Each acts within the grants of the part that calls it (Protocol §26, item 2).
5. **No organisation's data.** The catalogue is generalised from what one `[ORG]AION` in build needed; it holds none of that organisation's names, tools, values or data.

## The Services of `v0.1.0`

**The spine: how work and authority move**

| Service | Usual owner | Function, in one line |
|---|---|---|
| Runtime of the agents | the Top Management Group | Wakes every Chief of Staff and agent from its own queue, loads its pinned instruction and its notes, and lets it act only through the gateway (Standard §5.4, item 8) |
| Position service | the Top Management Group, on its human half | Runs the organisation's own mechanism for its human side: turns each assignment and revocation into an event of its own record and puts in force or withdraws the position's credential (Standard §5.4, item 9) |
| Shared queue | the core | The one queue of Work Items, with its router and its watchdog (Protocol §4, §6; §23, item 5) |
| Tool gateway | the core | The one door for every tool and engine call; checks each act against the signature list and the grants when it runs, logs it, and fails closed (Standard §4.4, item 11) |
| Stop service | the core | A stop door for every part, outside every AI; the gateway sends nothing without its heartbeat (Standard §4.3) |
| Tool front | the Top Management Group | The one door through which agents reach the organisation's own systems and tools; revoking there takes an agent's reach away wherever it runs |
| Operating record | the Engine Room, each part owning its own records | The managed store of the live state: Work Items, registers, grants and routing versions (Protocol §14) |
| Notifier | the Top Management Group | Brings each item to the position it waits for, by position code, never by a person's name |

**Records and evidence**

| Service | Usual owner | Function, in one line |
|---|---|---|
| Numbering and event store | the core | One readable number per record and one append-only store of events (Protocol §14; §23, item 4) |
| Register of acts and crossings | the Operations Event Register | Numbers and chains every formal act and crossing between units (Protocol §22) |
| Write-once evidence log | the core | A copy that cannot be changed, kept apart, of the gateway's record and the register's chain (Standard §4.4, item 24) |
| Library store | the Operations Event Register | Keeps preserved files, evidence packs and the organisation's Library assets, write-once |
| Restricted vault | Source Lifecycle | Keeps the organisation's most private sources behind their partition, answering references by version and hash (Standard §4.4, item 15) |
| Organisation directory | the Top Management Group | Serves, read-only, the organisation's units, positions by code, agents, rules and who does what |

**Identity, keys and security**

| Service | Usual owner | Function, in one line |
|---|---|---|
| Key service | the core, for its ceremony and quorum | A key for each Service, and signing keys under human dual control (Standard §4.4, item 18) |
| Secrets vault | the Engine Room | Holds every credential; Services read them by role when they run; nothing is written down |
| Observability | the Engine Room, its alerts owned by the risk function | Logs, one trace per Work Item and alarms, kept where no AI can change them |

**Engines, build and running**

| Service | Usual owner | Function, in one line |
|---|---|---|
| Engine gateway | the Engine Room | The one door to AI engines, bound by the tool gateway's engine register (Standard §4.4, item 11) |
| Second-engine relay | the Top Management Group | Brings the second and third engine to every challenge, and records which engine answered (the complete definition, §20, item 5) |
| Code and delivery | the Engine Room | Holds definitions and code, runs the builds, and loads a rule or a release only after checking its signature |
| Edge | the Engine Room | Names, certificates and the front door of every panel, page and Service |
| Backup and recovery | the Engine Room, the restore decided by a human position | Point-in-time recovery, copies kept apart, and a restore drill on a schedule |
| Cost meter | the Engine Room | A meter for each AIOC at the gateway, read with the spend rules (Protocol §10, item 8) |

**Kept outside on purpose.** A whistleblowing or reporting channel that must reach the governance seat without any AI is an outside Provider or a human route, never a Service of the organisation (Protocol §4.8). A shared panel is a Panel, not a Service (Standard §5.1, item 10). A unit's own simulators are its tools (Standard §5.4, item 6). An agent is filled into a Cell, never a Service.
