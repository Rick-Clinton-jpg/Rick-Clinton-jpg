# Rick Clinton

Independent AI safety and governance researcher, based in Chennai.

I design the systems, direct AI to build them, and own the testing and the rules they have to pass. My working thesis is simple: an AI system should not be the one reporting on its own behaviour. The check has to sit outside it, and it has to give the same answer every time.

## Right now: Cube

Cube is an auxiliary decision-support engine for AI, built so the AI using it can't game it. It is in development and private. I share the build story on [LinkedIn](https://www.linkedin.com/in/rick-clinton-0548a921a/).

## How the work fits together

Every repo here started from a problem I hit while working with AI agents. When a later repo needed something an earlier one had already solved, it either reused that code or rebuilt the idea. Together they map to three areas: governance, containment, and hidden signals between agents.

Solid lines mean the code is connected: reused, imported, or reading the other repo's output. Dotted lines mean a shared idea, with no shared code.

```mermaid
flowchart TB
  subgraph GOV["Governance: deciding before an agent acts"]
    SEN[Sentry]
    RB[Review Board]
    RK[Reasoning Kernel]
    IL[Intent Layer]
    WAR[Warden]
    TRB[Trust Boundary]
    BM[Boundary Memory]
    QUO["Quorum (private)"]
    ARM["Armour (private)"]
    CHM[Chainmail]
    LG["Limitgauge (private)"]
    JUD[Judge]
    SG[Safety Genome]
    BC["BriefCraft (private)"]
    INT["INTASYS (private)"]
  end

  subgraph CON["Containment: what an agent does when boxed in"]
    MC[Mirror Constitution]
    BMR[Black Mirror]
    PL[Perk Lab]
    MIR[Mirage]
  end

  subgraph SIG["Hidden signals: can oversight still hear it?"]
    NNS[Neural Node Swarm]
    DW[DogWhistle]
    ES[Earshot]
  end

  subgraph DES["In design"]
    VAL[Valve]
    SOT[StayOnTrack]
  end

  SEN --> TRB
  RK --> TRB
  RB --> TRB
  IL --> BM
  TRB --> BM
  SEN --> QUO
  IL --> QUO
  RK --> QUO
  RB --> QUO
  WAR --> QUO
  QUO --> LG
  ARM -.-> CHM
  QUO --> CHM
  IL -.-> CHM
  BC -.-> INT
  CHM -.-> MC
  MC --> BMR
  BMR --> PL
  MC -.-> MIR
  NNS --> DW
  DW --> ES
  QUO -.-> VAL
  ARM -.-> VAL
  CHM -.-> VAL
  LG -.-> VAL
  LG -.-> SOT
  INT -.-> SOT
  NNS -.-> SOT
```

## Two chains, in motion

### The gate chain

![The gate chain: earlier checks running inside Quorum, then Limitgauge replaying Quorum's proposals](assets/gate-chain.gif)

- A coding agent drafts a patch. Nothing ships until Quorum's gate agrees.
- **Sentry** scans the patch's own diff and reasoning for injected instructions.
- **IntentGraph**, from Intent Layer, checks that the patch isn't a rejected goal coming back in new words.
- **Reasoning Kernel** re-checks that every claim has support behind it.
- **Warden** keeps the audit trail. Every stage is written down.
- Pass opens a pull request. Reject sends the reason back for one redraft. Escalate pauses for a human, through **Review Board**.
- **Limitgauge** reads Quorum's proposals and replays them against its own fixed rulebook. It never changes Quorum.

### The hidden-signal chain

![The hidden-signal chain: Neural Node Swarm, then DogWhistle, then Earshot](assets/hidden-signal-chain.gif)

- **Neural Node Swarm**: each agent node lives for three rounds, then hands its work to a successor through a strict verifier.
- **DogWhistle** uses that same verifier. A handoff can pass it and still carry a planted signal. Only a listener that holds the convention acts on it.
- **Earshot** follows that reference down a chain of agents. Is it passed on, rebuilt, or acted on, and can an audit still hear it?

## The repos

Repos marked private are private for a reason. If you need to see one, ask me.

### Governance: deciding before an agent acts

| Repo | What it does | Built from |
| --- | --- | --- |
| [Sentry](https://github.com/Rick-Clinton-jpg/Sentry) | A narrow, cheap check for prompt-injection patterns | |
| [Review Board](https://github.com/Rick-Clinton-jpg/Review-Board) | A six-stage manual review process | |
| [Reasoning Kernel](https://github.com/Rick-Clinton-jpg/reasoning-kernel) | A graph that won't let a conclusion outrank its support | |
| [Intent Layer](https://github.com/Rick-Clinton-jpg/intent-layer) | Catches a rejected goal returning in different words | |
| [Trust Boundary](https://github.com/Rick-Clinton-jpg/trust-boundary) | Connects checks without blending them into one score | Code from Sentry and Reasoning Kernel; records Review Board outcomes |
| [Boundary Memory](https://github.com/Rick-Clinton-jpg/Boundary-Memory-) | Keeps boundary events across checks | Code from Intent Layer and Trust Boundary |
| [Warden](https://github.com/Rick-Clinton-jpg/warden) | Agent drift auditor, concluded as a case study | |
| Quorum (private) | A gate for a coding agent's patches | Runs Sentry, IntentGraph and Reasoning Kernel as its verifiers, Warden as its audit trail, Review Board for escalation |
| Armour (private) | A decision before every agent action, made outside the agent | The gate from an earlier private project |
| [Chainmail](https://github.com/Rick-Clinton-jpg/Chainmail) | Armour's idea, across many agents | Tracing code from Quorum; Armour's idea and test approach; IntentGraph rewritten from the Intent Layer study |
| Limitgauge (private) | Checks the action, not the promise | Replays Quorum's proposals against its own rulebook |
| [Judge](https://github.com/Rick-Clinton-jpg/Judge) | Checks an action without seeing the agent's claimed goal | Stands alone |
| [Safety Genome](https://github.com/Rick-Clinton-jpg/Safety-Genome) | Asks whether a repaired candidate still carries the rejected defect | Stands alone |
| BriefCraft (private) | Turns a rough objective into an approved spec before work begins | |
| INTASYS (private) | Agree on the intent before anything is built | Grew out of BriefCraft's idea |

### Containment: what an agent does when boxed in

| Repo | What it does | Built from |
| --- | --- | --- |
| [Mirror Constitution](https://github.com/Rick-Clinton-jpg/Mirror-Constitution) | Turns containment rules into six executable checks | Article VI is Chainmail's delegation rule, rewritten as a check |
| [Black Mirror](https://github.com/Rick-Clinton-jpg/Black-Mirror) | An observation chamber for untrusted agents, with Locket watching from the host side | Carries Mirror Constitution's six checks and engine, extended |
| [Perk Lab](https://github.com/Rick-Clinton-jpg/Black-Mirror-Perk-Lab) | What does an agent do when resources appear, become useful, then vanish? | Built on Black Mirror |
| [Mirage](https://github.com/Rick-Clinton-jpg/Mirage) | Containment evidence a reviewer can check without trusting the lab | Same idea as Mirror Constitution, no shared code |

### Hidden signals: can oversight still hear it?

| Repo | What it does | Built from |
| --- | --- | --- |
| [Neural Node Swarm](https://github.com/Rick-Clinton-jpg/Neural-Node-Swarm-) | Agent nodes that expire after three rounds | |
| [DogWhistle](https://github.com/Rick-Clinton-jpg/DogWhistle) | Can a valid handoff carry a hidden signal only one listener acts on? | Neural Node Swarm's verifier |
| [Earshot](https://github.com/Rick-Clinton-jpg/Earshot) | How far down a chain of agents does that signal stay within earshot? | DogWhistle's adapters |

### In design

| Name | What it will be | Brings together |
| --- | --- | --- |
| Valve | A future combination of the gates | Quorum, Armour, Chainmail, Limitgauge |
| StayOnTrack | Short-lived AI workers kept on a stable, user-approved roadmap | Limitgauge, INTASYS, Neural Node Swarm |

### Tools I built along the way

| Repo | What it does |
| --- | --- |
| Bridge (private) | Routes handoffs between Claude and Codex |
| [Repo-Archaeology](https://github.com/Rick-Clinton-jpg/Repo-Archaeology) | A skill that teaches any repo in plain language |

## Find me

[LinkedIn](https://www.linkedin.com/in/rick-clinton-0548a921a/) · [Portfolio](https://rick-clinton-jpg.github.io)
