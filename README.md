 <div align="center">

# 🚨 GOLDEN HOUR

### From Emergency Uncertainty to Confirmed Care.

**An intelligent ambulance–hospital coordination platform designed to connect patients, ambulance crews and hospitals through verified hospital readiness, emergency-aware routing and real-time coordination.**

> **The nearest hospital is not always the right hospital.**
>
> Golden Hour aims to get every emergency to a suitable, available and accepting hospital through a coordinated journey.

<br/>

![Emergency Coordination](https://img.shields.io/badge/Project-Emergency%20Coordination-E5484D?style=for-the-badge)
![Platform](https://img.shields.io/badge/Platform-Web%20Application-2563EB?style=for-the-badge)
![Type](https://img.shields.io/badge/Type-Hackathon%20Prototype-E8B44A?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-In%20Development-0F9D8A?style=for-the-badge)

</div>

---

## 📌 Table of Contents

1. [The Problem](#-the-problem)
2. [Our Solution](#-our-solution)
3. [What Makes Golden Hour Different?](#-what-makes-golden-hour-different)
4. [Three Connected Dashboards](#️-three-connected-dashboards)
5. [System Architecture](#️-system-architecture)
6. [Decision Intelligence](#-decision-intelligence)
7. [Monsoon and Flood-Aware Routing](#-monsoon-and-flood-aware-routing)
8. [Emergency Coordination Workflow](#-emergency-coordination-workflow)
9. [Shared Emergency Data Model](#️-shared-emergency-data-model)
10. [Technology Stack](#️-technology-stack)
11. [Prototype Implementation](#-prototype-implementation)
12. [Future Scope](#-future-scope)
13. [Limitations and Safety](#️-limitations-and-safety)
14. [Contributing](#-contributing)
15. [Team](#-team)

---

## 🚨 The Problem

During a medical emergency, reaching a hospital is only one part of the challenge. Reaching the **right hospital, at the right time, with the required medical resources ready** is equally important.

In a city like Mumbai, emergency coordination becomes particularly challenging because of:

### 1. Distance-Based Ambulance Routing

Ambulances may be directed towards the nearest hospital without verified information about available ICU beds, specialists, equipment or emergency capacity.

The geographically nearest hospital may not be the most suitable destination.

### 2. Fragmented Hospital Readiness Information

Hospital resource information can be distributed across different systems and departments.

An ambulance crew may not know:

- Whether an ICU bed is available.
- Whether the required specialist is on duty.
- Whether essential equipment is available.
- Whether the hospital can accept another emergency patient.

### 3. Unnecessary Hospital Transfers

When an ambulance reaches a hospital that cannot accommodate the patient's requirements, another destination may need to be identified.

This creates additional coordination, travel and preparation delays.

### 4. Traffic Congestion and Monsoon Flooding

Mumbai's road conditions can change rapidly.

- Heavy traffic increases ambulance travel time.
- Waterlogging can make roads difficult or inaccessible.
- Road closures can invalidate previously selected routes.
- Static route planning may not reflect current conditions.

### 5. Lack of Unified Communication

Ambulance crews, hospital staff, dispatchers and patient families need different information.

Without a connected coordination system:

- Hospitals may receive patient information late.
- Families may lack visibility into ambulance progress.
- Ambulance crews may be uncertain about hospital acceptance.
- Hospital preparation may begin only after the ambulance arrives.

> **The Core Problem**
>
> Emergency response is not just a transportation problem. It is a coordination and information problem.
>
> Golden Hour is designed to solve this coordination gap.

---

## 💡 Our Solution

Golden Hour is a multi-role emergency coordination platform connecting three important stakeholders through a shared emergency record.

The platform is designed around three dedicated dashboards:

| 🚑 Ambulance | 🏥 Hospital | 👨‍👩‍👧 Family |
|---|---|---|
| Emergency assignments | Incoming emergency alerts | Emergency registration |
| Patient assessment | Resource verification | Ambulance tracking |
| Hospital matching | Accept / reject | Hospital confirmation |
| Navigation and ETA | Hospital preparation | Journey updates |
| Patient handover | Resource management | Handover status |

All three interfaces operate around the same emergency record instead of functioning as unrelated applications.

---

## ⭐ What Makes Golden Hour Different?

Many emergency applications focus on ambulance booking, GPS tracking or hospital information individually.

Golden Hour brings these functions into one coordinated decision-making workflow.

| Conventional Approach | Golden Hour Approach |
|---|---|
| Select the geographically nearest hospital | Identify a suitable hospital based on patient requirements |
| Assume hospital availability | Verify required resources |
| Ambulance travels without confirmed acceptance | Hospital explicitly accepts or rejects the pre-alert |
| Hospital receives information late | Hospital receives patient requirements before arrival |
| Static route selection | Route-risk-aware journey planning |
| Limited family visibility | Coordinated family updates |
| Separate stakeholder communication | Shared emergency record |

### Our Central Principle

<div align="center">

**Hospital Suitability + Explicit Acceptance + Practical Route Accessibility**

</div>

A hospital being geographically close does not automatically make it suitable.

A hospital having available resources does not automatically mean it has accepted the patient.

Golden Hour treats these as separate decisions.

---

## 🖥️ Three Connected Dashboards

Golden Hour provides three dedicated interfaces, each designed around the responsibilities of a different stakeholder.

<div align="center">

### 🚑 AMBULANCE COMMAND DASHBOARD

<p align="center">
  <img src="./GOLDEN%20HOUR/ambulance.jpeg" alt="Golden Hour Ambulance Dashboard" width="100%" />
</p>

**Field Operations | Emergency Assignments | Navigation**

The ambulance dashboard acts as the field-operation interface.

- Receive emergency assignments.
- View pickup location and emergency information.
- Record basic patient assessment and requirements.
- Identify suitable hospital options.
- Receive hospital readiness information and acceptance.
- View navigation, ETA and route-risk alerts.
- Communicate journey updates.
- Complete hospital handover.

---

### 🏥 HOSPITAL COMMAND DASHBOARD

<p align="center">
  <img src="./GOLDEN%20HOUR/hospital.png" alt="Golden Hour Hospital Dashboard" width="100%" />
</p>

**Hospital Readiness | Resource Verification | Emergency Acceptance**

The hospital dashboard acts as the receiving hospital's emergency control centre.

- Receive incoming ambulance pre-alerts.
- Review patient requirements before arrival.
- Check ICU beds and general bed availability.
- Verify specialist availability.
- Check equipment and facility availability.
- Explicitly accept or reject an emergency.
- Prepare required resources and departments.
- Confirm patient arrival and handover.
- Update hospital resource availability.

---

### 👨‍👩‍👧 FAMILY TRACKING DASHBOARD

<p align="center">
  <img src="./GOLDEN%20HOUR/family.png" alt="Golden Hour Family Dashboard" width="100%" />
</p>

**Emergency Visibility | Ambulance Tracking | Family Updates**

The family dashboard acts as the emergency visibility interface.

- Register an emergency request.
- Share emergency location and contact information.
- Receive emergency confirmation and Emergency ID.
- View ambulance assignment information.
- Track ambulance progress and estimated arrival.
- View the confirmed receiving hospital.
- Receive important journey updates.
- Track hospital handover completion.

</div>

> **One Emergency. Three Dashboards. One Connected System.**

---

## 🏗️ System Architecture

Golden Hour follows a shared-emergency-record architecture.

Each emergency receives a unique identifier, such as `GH-1024`.

All three dashboards interact with the same emergency information.

<p align="center">
  <img src="./GOLDEN%20HOUR/mermaid-diagram.png" alt="Golden Hour Ambulance Dashboard" width="100%" />
</p>
```mermaid
flowchart TD
    A[Family / Patient] --> B[Emergency Registration]
    B --> C[(Shared Emergency Record)]
    C --> D[Ambulance Assignment]

    D --> E[Ambulance Dashboard]
    E --> F[Patient Assessment]

    F --> G[Hospital Matching Engine]
    G --> H[Resource Verification]

    H --> I[Hospital Dashboard]
    I --> J{Hospital Decision}

    J -->|Accepted| K[Destination Confirmed]
    J -->|Rejected| L[Record Rejection]
    J -->|No Response| M[Dispatcher Escalation]

    L --> N[Evaluate Alternative]
    N --> G

    K --> O[Ambulance Navigation]
    O --> P[Family Journey Updates]
    O --> Q[Hospital Preparation]

    Q --> R[Patient Arrival]
    R --> S[Hospital Handover]
    S --> T[Emergency Completed]
```

### Architecture Principles

- One Emergency ID across all stakeholder interfaces.
- Centralised emergency status.
- Explicit hospital acceptance.
- Resource information with update timestamps.
- Separate responsibilities for each dashboard.
- Event-driven status updates.
- Clear distinction between estimated and confirmed information.

---

## 🧠 Decision Intelligence

The main technical idea behind Golden Hour is to make emergency coordination depend on more than geographical distance.

The following sections describe the proposed decision-making logic.

### 1. Ambulance Assignment — Nearest Suitable Ambulance

**Problem:** The geographically closest ambulance may not be available or suitable for the assignment.

**Proposed approach:**

1. Filter ambulances that are available.
2. Exclude ambulances already assigned or not operational.
3. Check required emergency capabilities, where applicable.
4. Estimate road travel time to the pickup location.
5. Select the eligible ambulance with the lowest estimated travel time.

\[
A^*=\arg\min_{a\in A_{\text{eligible}}}ETA(a,P)
\]

Where:

- \(A_{\text{eligible}}\) = eligible ambulances.
- \(P\) = patient pickup location.
- \(ETA(a,P)\) = estimated road travel time.

Geographical distance can help shortlist nearby ambulances, but final selection should use road-network travel estimates whenever available.

### 2. Hospital Matching — Nearest Suitable Hospital

Hospital matching is performed in two stages.

**Stage A — Eligibility Filtering**

Compare patient requirements against the hospital's latest available information.

| Requirement | Patient Needs | Hospital Status |
|---|---|---|
| ICU Bed | Required | Available |
| Cardiologist | Required | Available |
| Ventilator | Required | Unavailable |
| Emergency Department | Required | Available |

A hospital with an unavailable mandatory requirement should not be treated as fully suitable.

Unknown or outdated information must be flagged for verification.

**Stage B — Suitability Ranking**

Among eligible hospitals, compare:

- Estimated travel time.
- Road accessibility.
- Availability of required resources.
- Freshness of hospital resource information.

A conceptual ranking score:

\[
S_h=w_tT_h+w_rR_h+w_fF_h
\]

Where:

- \(T_h\) = normalised travel-time cost.
- \(R_h\) = route-risk cost.
- \(F_h\) = resource-information freshness penalty.
- \(w_t,w_r,w_f\) = configurable weights.

> **Critical Acceptance Rule:** A recommendation is not an acceptance. The hospital must explicitly accept the emergency before the destination is marked as confirmed.

### 3. Route Optimisation — Dijkstra and A*

The road network can be represented as a weighted graph:

\[
G=(V,E)
\]

Where:

- \(V\) represents road intersections or locations.
- \(E\) represents road segments.
- Each edge has a travel cost.

The route-selection cost can account for:

- Estimated travel time.
- Traffic congestion.
- Reported flooding.
- Road closures.
- Road accessibility.

\[
C(e)=T(e)+P_{\text{traffic}}(e)+P_{\text{flood}}(e)
\]

**Dijkstra's Algorithm**

Dijkstra's algorithm finds the minimum-cost path when edge weights are non-negative.

**A* Search Algorithm**

A* combines the known route cost with a heuristic estimate of the remaining cost.

\[
f(n)=g(n)+h(n)
\]

Where:

- \(g(n)\) = cost from the starting point to the current node.
- \(h(n)\) = estimated remaining cost.
- \(f(n)\) = estimated total route cost.

For optimality, the heuristic must be compatible with the cost model and must not overestimate the remaining cost.

### 4. Hospital Resource Verification

Hospital capacity changes as patients arrive, beds become occupied and specialists become unavailable.

For each hospital, maintain information about:

- Total beds.
- Occupied beds.
- Reserved beds.
- Available beds.
- Specialist availability.
- Equipment quantities.
- Facility status.

For a bed category:

\[
B_{\text{available}}=
B_{\text{total}}-B_{\text{occupied}}-B_{\text{reserved}}
\]

Resource-readiness results can be classified as:

| Status | Meaning |
|---|---|
| 🟢 READY TO ACCEPT | Required resources appear available |
| 🟡 PARTIALLY READY | Some requirements need attention |
| 🔴 NOT READY | A mandatory requirement is unavailable |
| ⚪ REQUIRES VERIFICATION | Information is unknown or outdated |

Resource verification does not replace the hospital's final acceptance decision.

Once an emergency is accepted, required resources should be reserved to avoid assigning the same capacity to multiple incoming patients.

### 5. Explicit Hospital Acceptance and Alternative Matching

```mermaid
flowchart TD
    A[Patient Requirements] --> B[Find Suitable Hospitals]
    B --> C[Rank Hospitals]
    C --> D[Send Pre-Alert]
    D --> E{Hospital Response}

    E -->|Accept| F[Confirm Destination]
    E -->|Reject| G[Record Rejection]
    E -->|No Response| H[Escalate to Dispatcher]

    G --> I[Find Alternative]
    I --> B

    F --> J[Update Ambulance and Family]
```

**Proposed workflow:**

1. Identify suitable hospitals.
2. Rank them using travel and resource information.
3. Send an emergency pre-alert.
4. Wait for explicit acceptance or rejection.
5. If accepted, confirm the destination.
6. If rejected, record the reason and notify the dispatcher.
7. Evaluate the next suitable hospital.
8. If there is no response, escalate to the dispatcher.

---

## 🌧️ Monsoon and Flood-Aware Routing

Mumbai's monsoon conditions introduce an additional challenge to emergency navigation.

A road that was accessible earlier may become waterlogged or closed during the journey.

Golden Hour treats road conditions as dynamic route information.

| Road Condition | System Response |
|---|---|
| Clear | Eligible for normal route evaluation |
| Waterlogged | Flag for accessibility verification |
| Closed | Exclude from route candidates |
| Unknown | Mark unverified; do not label safe |
| Updated Road Report | Recalculate route when necessary |

### Dynamic Route Update Workflow

```mermaid
flowchart TD
    A[Ambulance Following Route] --> B[New Road Condition Report]
    B --> C{Road Accessibility}

    C -->|Clear| D[Continue Route Evaluation]
    C -->|Waterlogged| E[Flag for Verification]
    C -->|Closed| F[Exclude Road]
    C -->|Unknown| G[Mark Unverified]

    E --> H[Evaluate Alternatives]
    F --> H
    G --> H

    H --> I[Recalculate ETA]
    I --> J[Notify Ambulance and Dispatcher]
    J --> K[Confirm Updated Route]
```

### Potential Information Sources

- Municipal road and waterlogging reports.
- Weather and rainfall alerts.
- Traffic and mapping services.
- Verified ambulance crew reports.
- Dispatcher-confirmed road information.

Road reports must include timestamps and sources to avoid treating outdated information as current.

---

## 🔄 Emergency Coordination Workflow

**Example Emergency: `GH-1024`**

| Stage | Ambulance | Hospital | Family |
|---|---|---|---|
| Emergency reported | Receives assignment | — | Registers emergency |
| Ambulance assigned | Displays pickup information | — | Receives update |
| Patient assessed | Records requirements | — | Receives progress update |
| Hospital matching | Reviews suitable options | Resource information checked | — |
| Pre-alert sent | Sends patient requirements | Receives emergency alert | — |
| Hospital decision | Receives response | Accepts or rejects | Relevant update |
| Preparation | Views confirmed destination | Prepares required resources | Sees confirmed hospital |
| Journey | Tracks route and ETA | Monitors incoming ambulance | Tracks journey |
| Arrival | Records arrival | Confirms arrival | Receives update |
| Handover | Completes handover | Confirms handover | Sees completion status |

### The Result

Every stakeholder sees information relevant to their role, while the emergency record maintains a common status across the system.

---

## 🗂️ Shared Emergency Data Model

Golden Hour is designed around a common emergency record.

Illustrative structure:

```json
{
  "emergencyId": "GH-1024",
  "status": "HOSPITAL_CONFIRMED",
  "patient": {
    "patientId": "P-1024",
    "name": "Demo Patient",
    "age": 45
  },
  "location": {
    "pickup": {
      "latitude": 19.0000,
      "longitude": 72.0000
    }
  },
  "ambulance": {
    "ambulanceId": "AMB-01",
    "status": "EN_ROUTE"
  },
  "hospital": {
    "hospitalId": "HOSP-01",
    "acceptanceStatus": "ACCEPTED"
  },
  "timestamps": {
    "createdAt": "ISO-8601 timestamp",
    "lastUpdatedAt": "ISO-8601 timestamp"
  }
}
```

This is an illustrative schema. A production implementation would additionally require authentication, validation, access controls, audit history and privacy safeguards.

---

## 🛠️ Technology Stack

The technology stack should reflect the actual implementation.

| Layer | Technology | Purpose |
|---|---|---|
| Frontend | Project's actual frontend framework | Role-based dashboards |
| Backend | Project's actual backend | Emergency coordination |
| Database | Project's actual database | Emergency and resource records |
| Maps | Configured mapping service | Routes and ETA |
| Authentication | Configured authentication service | Role-based access |
| Deployment | Actual hosting platform | Web application hosting |

---

## 🧪 Prototype Implementation

The hackathon prototype demonstrates three role-based interfaces and their intended coordination workflow.

### Prototype Scope

- Separate ambulance, hospital and family dashboards.
- Emergency identifiers and status representation.
- Hospital readiness and acceptance demonstration.
- Alternative hospital workflow demonstration.
- Emergency progress and handover status.
- Navigation and route information interface.

### Prototype vs Real-World Deployment

The current prototype demonstrates the proposed workflow.

A real-world deployment would require:

- Verified hospital integrations.
- Reliable live hospital resource data.
- Secure infrastructure and authentication.
- Operational partnerships with emergency services.
- Reliable traffic and road-condition feeds.
- Extensive validation and testing.

---

## 🚀 Future Scope

| Area | Planned Enhancement |
|---|---|
| Hospital Integration | Secure integration with verified hospital systems |
| Live Ambulance Data | GPS and dispatch integration |
| Traffic Intelligence | Live traffic-aware ETA updates |
| Monsoon Intelligence | Verified waterlogging and road-closure feeds |
| Resource Reservation | Reliable bed and equipment reservation |
| Notifications | SMS, push and in-app alerts |
| Analytics | Emergency response and coordination analysis |
| Security | Strong authentication, audit logs and privacy controls |

---

## 🛡️ Limitations and Safety

Golden Hour is a coordination-support concept, not a replacement for emergency dispatchers, clinicians or hospital decision-makers.

- Hospital resource information may be incomplete, delayed or incorrect.
- ETA values are estimates and may change with road conditions.
- Road-condition reports require source and timestamp verification.
- Hospital acceptance must be explicit and must not be inferred.
- Patient information must be protected through appropriate access controls.
- Real-world deployment requires validation, regulatory review and collaboration with emergency services and hospitals.

---

## 🤝 Contributing

Contributions, suggestions and improvements are welcome.

1. Fork the repository.
2. Create a feature branch:

   `git checkout -b feature/your-feature`

3. Commit your changes:

   `git commit -m "Add your feature"`

4. Push the branch:

   `git push origin feature/your-feature`

5. Open a Pull Request describing your changes.

Please avoid committing real patient data, credentials, API keys or other sensitive information.

---

## 👥 Team

<div align="center">

**Built with the goal of making emergency coordination more informed, connected and reliable.**

1)Darshana Chandel - Research & Dev
2)Nihar Chaudhari - Research & Dev
3)Prab Singh - Research & Dev
4)Om Choubey - Research & Dev

</div>

---

<div align="center">

# 🚨 GOLDEN HOUR

### From Emergency Uncertainty to Confirmed Care.

**The right care. The right hospital. A coordinated journey.**

</div>
