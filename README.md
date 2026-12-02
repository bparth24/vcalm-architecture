# VCALM architecture: perspective views

The VCALM architecture as one overview diagram, followed by four perspective views. Every view uses the same components as the overview, so the shared parts are explained once and each view highlights only what it uses.

## How to read the diagrams

- **Same components in every view.** In the four perspective views, components a view doesn't use are faded, not removed.
- **Colours.** Teal is the shared core (coordinator, workflow service, exchange client). Purple is a role's own services. Grey is people.
- **Trust boundary.** The two dashed boxes are different parties: the issuer's or verifier's systems, and the holder's.
- **Numbered steps.** In each perspective view, the arrows it uses are numbered in order and explained below the diagram.

---

## Overview: all components

```mermaid
flowchart TB
  subgraph L["Coordinator side: issuer or verifier"]
    admin(["Admin"])
    coord["<b>Coordinator</b><br/>server + website"]
    wf[/"<b>Workflow service</b><br/>workflows + exchanges"/]
    iss("<b>Issuer service</b><br/>signs VCs")
    ver("<b>Verifier service</b><br/>checks proofs")
    status[/"<b>Status service</b>"\]
  end
  subgraph R["Holder side"]
    holder(["Holder"])
    client["<b>Exchange client</b><br/>wallet"]
    hsvc("<b>Holder service</b><br/>signs VPs")
  end
  admin -->|"create workflow"| wf
  coord -->|"create exchange, get exchange state"| wf
  coord -.->|"exchange URL: QR code, CHAPI, link"| client
  client -->|"use exchange"| wf
  holder -->|"uses"| client
  wf -->|"issue VCs"| iss
  wf -->|"verify VPs"| ver
  ver -->|"check status"| status
  coord -->|"manage status"| status
  client -->|"create VPs"| hsvc
  classDef core fill:#E1F5EE,stroke:#0F6E56,color:#04342C
  classDef role fill:#EEEDFE,stroke:#534AB7,color:#26215C
  classDef people fill:#F1EFE8,stroke:#5F5E5A,color:#2C2C2A
  classDef faded fill:#FAFAFA,stroke:#DDDDDD,color:#BBBBBB
  style L fill:#FFFFFF,stroke:#888780,stroke-dasharray:6 4
  style R fill:#FFFFFF,stroke:#888780,stroke-dasharray:6 4
  class admin people
  class coord core
  class wf core
  class iss role
  class ver role
  class status role
  class holder people
  class client core
  class hsvc role
  linkStyle 0 stroke:#444441,stroke-width:2px,color:#2C2C2A
  linkStyle 1 stroke:#444441,stroke-width:2px,color:#2C2C2A
  linkStyle 2 stroke:#444441,stroke-width:2px,color:#2C2C2A
  linkStyle 3 stroke:#444441,stroke-width:2px,color:#2C2C2A
  linkStyle 4 stroke:#444441,stroke-width:2px,color:#2C2C2A
  linkStyle 5 stroke:#444441,stroke-width:2px,color:#2C2C2A
  linkStyle 6 stroke:#444441,stroke-width:2px,color:#2C2C2A
  linkStyle 7 stroke:#444441,stroke-width:2px,color:#2C2C2A
  linkStyle 8 stroke:#444441,stroke-width:2px,color:#2C2C2A
  linkStyle 9 stroke:#444441,stroke-width:2px,color:#2C2C2A
```

This is the whole architecture in one picture. The four views that follow use exactly these components and connections, each highlighting only the parts one perspective uses.

**Coordinator side (issuer or verifier):**

- **Admin:** creates workflows at the workflow service.
- **Coordinator (server + website):** applies the party's business rules, creates exchanges, checks their state, passes exchange URLs to the holder's wallet, and manages credential status.
- **Workflow service:** stores workflows and runs exchanges. During an exchange it calls the issuer service to issue VCs or the verifier service to verify VPs.
- **Issuer service:** signs verifiable credentials.
- **Verifier service:** checks proofs, and checks credential status at the status service.
- **Status service:** records whether credentials are still valid (for example, revoked or suspended).

**Holder side:**

- **Holder:** the person who uses the wallet.
- **Exchange client (wallet):** receives the exchange URL, uses the exchange at the other party's workflow service, and asks its holder service to create presentations.
- **Holder service:** creates and signs verifiable presentations.

The two dashed boxes are usually different parties. The only connections between them are the exchange URL handoff and the wallet using the exchange.

---

## 1. Shared core (coordinator view)

```mermaid
flowchart TB
  subgraph L["Coordinator side: issuer or verifier"]
    admin(["Admin"])
    coord["<b>Coordinator</b><br/>server + website"]
    wf[/"<b>Workflow service</b><br/>workflows + exchanges"/]
    iss("<b>Issuer service</b><br/>signs VCs")
    ver("<b>Verifier service</b><br/>checks proofs")
    status[/"<b>Status service</b>"\]
  end
  subgraph R["Holder side"]
    holder(["Holder"])
    client["<b>Exchange client</b><br/>wallet"]
    hsvc("<b>Holder service</b><br/>signs VPs")
  end
  admin -->|"create workflow"| wf
  coord -->|"A: create exchange, get exchange state"| wf
  coord -.->|"B: exchange URL: QR code, CHAPI, link"| client
  client -->|"C: use exchange"| wf
  holder -->|"uses"| client
  wf -->|"issue VCs"| iss
  wf -->|"verify VPs"| ver
  ver -->|"check status"| status
  coord -->|"manage status"| status
  client -->|"create VPs"| hsvc
  classDef core fill:#E1F5EE,stroke:#0F6E56,color:#04342C
  classDef role fill:#EEEDFE,stroke:#534AB7,color:#26215C
  classDef people fill:#F1EFE8,stroke:#5F5E5A,color:#2C2C2A
  classDef faded fill:#FAFAFA,stroke:#DDDDDD,color:#BBBBBB
  style L fill:#FFFFFF,stroke:#888780,stroke-dasharray:6 4
  style R fill:#FFFFFF,stroke:#888780,stroke-dasharray:6 4
  class admin faded
  class coord core
  class wf core
  class iss faded
  class ver faded
  class status faded
  class holder faded
  class client core
  class hsvc faded
  linkStyle 0 stroke:#DDDDDD,color:#BBBBBB
  linkStyle 1 stroke:#444441,stroke-width:2px,color:#2C2C2A
  linkStyle 2 stroke:#444441,stroke-width:2px,color:#2C2C2A
  linkStyle 3 stroke:#444441,stroke-width:2px,color:#2C2C2A
  linkStyle 4 stroke:#DDDDDD,color:#BBBBBB
  linkStyle 5 stroke:#DDDDDD,color:#BBBBBB
  linkStyle 6 stroke:#DDDDDD,color:#BBBBBB
  linkStyle 7 stroke:#DDDDDD,color:#BBBBBB
  linkStyle 8 stroke:#DDDDDD,color:#BBBBBB
  linkStyle 9 stroke:#DDDDDD,color:#BBBBBB
```

Every VCALM interaction uses the same three components:

- **Coordinator (server + website):** applies the party's business rules and decides when an interaction can happen.
- **Workflow service:** stores workflow configurations and runs the exchanges created from them.
- **Exchange client (wallet):** carries out the exchange.

- **A.** The coordinator creates an exchange at the workflow service. It can check the exchange's state at any time.
- **B.** The coordinator passes the exchange URL to the client.
- **C.** The client uses the exchange. From then on, the exchange runs between the client and the workflow service; the coordinator only checks its state.

"Issuer" and "verifier" are not separate architectures. They describe which services (purple) the workflow service is connected to.

---

## 2. Issuer perspective

```mermaid
flowchart TB
  subgraph L["Coordinator side: issuer or verifier"]
    admin(["Admin"])
    coord["<b>Coordinator</b><br/>server + website"]
    wf[/"<b>Workflow service</b><br/>workflows + exchanges"/]
    iss("<b>Issuer service</b><br/>signs VCs")
    ver("<b>Verifier service</b><br/>checks proofs")
    status[/"<b>Status service</b>"\]
  end
  subgraph R["Holder side"]
    holder(["Holder"])
    client["<b>Exchange client</b><br/>wallet"]
    hsvc("<b>Holder service</b><br/>signs VPs")
  end
  admin -->|"1: create workflow"| wf
  coord -->|"2: create exchange, get exchange state"| wf
  coord -.->|"3: exchange URL: QR code, CHAPI, link"| client
  client -->|"4: use exchange"| wf
  holder -->|"uses"| client
  wf -->|"5: issue VCs"| iss
  wf -->|"verify VPs"| ver
  ver -->|"check status"| status
  coord -->|"6: manage status"| status
  client -->|"create VPs"| hsvc
  classDef core fill:#E1F5EE,stroke:#0F6E56,color:#04342C
  classDef role fill:#EEEDFE,stroke:#534AB7,color:#26215C
  classDef people fill:#F1EFE8,stroke:#5F5E5A,color:#2C2C2A
  classDef faded fill:#FAFAFA,stroke:#DDDDDD,color:#BBBBBB
  style L fill:#FFFFFF,stroke:#888780,stroke-dasharray:6 4
  style R fill:#FFFFFF,stroke:#888780,stroke-dasharray:6 4
  class admin people
  class coord core
  class wf core
  class iss role
  class ver faded
  class status role
  class holder faded
  class client core
  class hsvc faded
  linkStyle 0 stroke:#444441,stroke-width:2px,color:#2C2C2A
  linkStyle 1 stroke:#444441,stroke-width:2px,color:#2C2C2A
  linkStyle 2 stroke:#444441,stroke-width:2px,color:#2C2C2A
  linkStyle 3 stroke:#444441,stroke-width:2px,color:#2C2C2A
  linkStyle 4 stroke:#DDDDDD,color:#BBBBBB
  linkStyle 5 stroke:#444441,stroke-width:2px,color:#2C2C2A
  linkStyle 6 stroke:#DDDDDD,color:#BBBBBB
  linkStyle 7 stroke:#DDDDDD,color:#BBBBBB
  linkStyle 8 stroke:#444441,stroke-width:2px,color:#2C2C2A
  linkStyle 9 stroke:#DDDDDD,color:#BBBBBB
```

1. An admin creates a workflow that contains `issueRequests`, credential templates, and permission to use the issuer service.
2. When its business rules allow it (for example, after an employee has signed in), the coordinator creates an exchange and gets an exchange URL back. It can check the exchange's state through this same connection.
3. The coordinator gives the URL to the holder's wallet (by QR code, CHAPI, or a link).
4. The wallet uses the exchange. The workflow may first ask it for a presentation, such as DID authentication.
5. The workflow service has the issuer service sign the credentials, then returns them to the wallet.
6. The coordinator manages credential status at the status service.

---

## 3. Verifier perspective

```mermaid
flowchart TB
  subgraph L["Coordinator side: issuer or verifier"]
    admin(["Admin"])
    coord["<b>Coordinator</b><br/>server + website"]
    wf[/"<b>Workflow service</b><br/>workflows + exchanges"/]
    iss("<b>Issuer service</b><br/>signs VCs")
    ver("<b>Verifier service</b><br/>checks proofs")
    status[/"<b>Status service</b>"\]
  end
  subgraph R["Holder side"]
    holder(["Holder"])
    client["<b>Exchange client</b><br/>wallet"]
    hsvc("<b>Holder service</b><br/>signs VPs")
  end
  admin -->|"1: create workflow"| wf
  coord -->|"2: create exchange, get exchange state"| wf
  coord -.->|"3: exchange URL: QR code, CHAPI, link"| client
  client -->|"4: use exchange"| wf
  holder -->|"uses"| client
  wf -->|"issue VCs"| iss
  wf -->|"5: verify VPs"| ver
  ver -->|"6: check status"| status
  coord -->|"manage status"| status
  client -->|"create VPs"| hsvc
  classDef core fill:#E1F5EE,stroke:#0F6E56,color:#04342C
  classDef role fill:#EEEDFE,stroke:#534AB7,color:#26215C
  classDef people fill:#F1EFE8,stroke:#5F5E5A,color:#2C2C2A
  classDef faded fill:#FAFAFA,stroke:#DDDDDD,color:#BBBBBB
  style L fill:#FFFFFF,stroke:#888780,stroke-dasharray:6 4
  style R fill:#FFFFFF,stroke:#888780,stroke-dasharray:6 4
  class admin people
  class coord core
  class wf core
  class iss faded
  class ver role
  class status role
  class holder faded
  class client core
  class hsvc faded
  linkStyle 0 stroke:#444441,stroke-width:2px,color:#2C2C2A
  linkStyle 1 stroke:#444441,stroke-width:2px,color:#2C2C2A
  linkStyle 2 stroke:#444441,stroke-width:2px,color:#2C2C2A
  linkStyle 3 stroke:#444441,stroke-width:2px,color:#2C2C2A
  linkStyle 4 stroke:#DDDDDD,color:#BBBBBB
  linkStyle 5 stroke:#DDDDDD,color:#BBBBBB
  linkStyle 6 stroke:#444441,stroke-width:2px,color:#2C2C2A
  linkStyle 7 stroke:#444441,stroke-width:2px,color:#2C2C2A
  linkStyle 8 stroke:#DDDDDD,color:#BBBBBB
  linkStyle 9 stroke:#DDDDDD,color:#BBBBBB
```

This view has the same core as the issuer view; only the purple services change.

1. An admin creates a workflow whose step includes a `verifiablePresentationRequest` and permission to use the verifier service.
2. The coordinator creates an exchange and gets an exchange URL back.
3. The coordinator gives the URL to the holder's wallet.
4. The wallet uses the exchange, receives the request, and sends back a verifiable presentation.
5. The workflow service has the verifier service check the proofs.
6. The verifier service checks each credential's status.

Afterwards, the coordinator reads the exchange state and applies its own business rules before accepting the result. The verifier service only checks that the credentials are authentic and current.

---

## 4. Holder perspective

```mermaid
flowchart TB
  subgraph L["Coordinator side: issuer or verifier"]
    admin(["Admin"])
    coord["<b>Coordinator</b><br/>server + website"]
    wf[/"<b>Workflow service</b><br/>workflows + exchanges"/]
    iss("<b>Issuer service</b><br/>signs VCs")
    ver("<b>Verifier service</b><br/>checks proofs")
    status[/"<b>Status service</b>"\]
  end
  subgraph R["Holder side"]
    holder(["Holder"])
    client["<b>Exchange client</b><br/>wallet"]
    hsvc("<b>Holder service</b><br/>signs VPs")
  end
  admin -->|"create workflow"| wf
  coord -->|"create exchange, get exchange state"| wf
  coord -.->|"2: exchange URL: QR code, CHAPI, link"| client
  client -->|"3: use exchange"| wf
  holder -->|"1: uses"| client
  wf -->|"issue VCs"| iss
  wf -->|"verify VPs"| ver
  ver -->|"check status"| status
  coord -->|"manage status"| status
  client -->|"4: create VPs"| hsvc
  classDef core fill:#E1F5EE,stroke:#0F6E56,color:#04342C
  classDef role fill:#EEEDFE,stroke:#534AB7,color:#26215C
  classDef people fill:#F1EFE8,stroke:#5F5E5A,color:#2C2C2A
  classDef faded fill:#FAFAFA,stroke:#DDDDDD,color:#BBBBBB
  style L fill:#FFFFFF,stroke:#888780,stroke-dasharray:6 4
  style R fill:#FFFFFF,stroke:#888780,stroke-dasharray:6 4
  class admin faded
  class coord faded
  class wf core
  class iss faded
  class ver faded
  class status faded
  class holder people
  class client core
  class hsvc role
  linkStyle 0 stroke:#DDDDDD,color:#BBBBBB
  linkStyle 1 stroke:#DDDDDD,color:#BBBBBB
  linkStyle 2 stroke:#444441,stroke-width:2px,color:#2C2C2A
  linkStyle 3 stroke:#444441,stroke-width:2px,color:#2C2C2A
  linkStyle 4 stroke:#444441,stroke-width:2px,color:#2C2C2A
  linkStyle 5 stroke:#DDDDDD,color:#BBBBBB
  linkStyle 6 stroke:#DDDDDD,color:#BBBBBB
  linkStyle 7 stroke:#DDDDDD,color:#BBBBBB
  linkStyle 8 stroke:#DDDDDD,color:#BBBBBB
  linkStyle 9 stroke:#444441,stroke-width:2px,color:#2C2C2A
```

This view shows the holder's side, where the wallet is the exchange client.

1. The holder uses a wallet (a holder coordinator), which applies the holder's own approval rules.
2. The wallet receives an exchange URL from an issuer's or verifier's coordinator.
3. The wallet uses the exchange at that other party's workflow service, and may be asked for a presentation.
4. The wallet has its holder service create and sign the presentation, then sends it. In return it gets credentials, a result, or a `redirectUrl`.

The holder starts every flow; issuers and verifiers can't push credentials to the wallet. A holder can also run its own workflow service and create exchanges using the same core pattern.
