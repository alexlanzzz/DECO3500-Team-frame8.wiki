# Cotrip Design Process Overview

## Conference Poster & Promotional Material
<img width="1587" height="2245" alt="aa676d6b826d2475f3f4e0763bae3bf9" src="https://github.com/user-attachments/assets/6e36b18a-0c45-4430-8758-df8a871fa744" />

## Prototype Access & Usage
- **Repository**: `https://github.com/<org>/DECO3500-Team-frame8`
- **Working build**: `web-app/`
- **Run locally**:
  1. `npm install`
  2. `npm start` → opens `http://localhost:3000`
  3. Optional: add `REACT_APP_GOOGLE_MAPS_API_KEY` and `REACT_APP_GOOGLE_PLACES_API_KEY` to `.env` for full map features

- **Login**: Not required. Reset demo data with `localStorage.clear()` in the browser console.

---

## Summary: Opportunity & Response
Students planning group day trips around Brisbane reported “decision deadlock”: ideas scattered across chats, unclear consensus, and forgotten logistics. Cotrip reframes planning as a shared journey by combining swipe-based destination voting, collaborative to-dos, consensus tracking, and a live journey map, so teams see progress at a glance.

Guided by the [Design for Location](https://designforlocation.org/) framework, we focused on:
1. **Visibility of consensus** – Agreement dashboard & Trip Summary.
2. **Lightweight negotiation** – Destination swipes and turn-based to-dos.
3. **Situated awareness** – JourneyMap filters and teammate overlays.
<img width="875" height="166" alt="mapview1" src="https://github.com/user-attachments/assets/72d9bc22-3cb0-4e24-8d43-c287a686fe57" />
<img width="714" height="775" alt="db826358-4654-41e3-8cdd-325344282608" src="https://github.com/user-attachments/assets/976ab6c7-9803-4638-a4b9-c283cc4aa232" />
<img width="360" height="421" alt="image" src="https://github.com/user-attachments/assets/6131c518-9dc5-4b34-b65d-9ea604ab9dc6" />


---

## Process Narrative

### 1. Discover
Our process followed a research-through-design approach, combining user research, theoretical framing, and iterative prototyping. Guided by the Design for Location framework, we moved from identifying communication breakdowns in group trip planning to developing lightweight, asynchronous collaboration tools.
### Phase 1: Discovering Coordination Barriers
Early interviews with university students revealed several recurring issues when organising group day trips:

> “They’ll have places they really want to go, and I’ll ask them in advance… Once it’s done, there won’t be any major issues.” — *Interview 2*  
> “After we finished, we showed them the results, and they didn’t even bother to confirm.” — *Interview 2*  
> “I only go when they ask me to… I get anxious and might just say I don’t want to go.” — *Interview 4*  
> “We don’t have high requirements for real-time presence… We just need to make simple edits or suggestions.” — *Interview 1*  
> “They might say it’s okay, and I wouldn’t even look closely. But once I got there, I thought, ‘It’s not okay,’ so I moved out.” — *Interview 3*

These interviews highlighted four major coordination barriers:
1. **Dominance imbalance** – proactive planners took control while others stayed passive.  
2. **Avoidance of confrontation** – students hesitated to express disagreement.  
3. **Asynchronous scheduling** – group members rarely online at the same time.  
4. **Overwhelmed agreement** – users agreed out of convenience rather than true consensus.

### Phase 2: Translating Insights into Design
We mapped each user issue to a corresponding design intervention through iterative sketching and paper prototyping:

| **Observed Problem** | **Design Response** | **Theoretical Grounding** |
|-----------------------|---------------------|----------------------------|
| Dominant planners override passive members | **Swipe-based preference selection** lets each user express interest privately and independently before group voting. | Low-pressure choice framing reduces social conformity bias. |
| Fear of confrontation | **Quick-response cards and lightweight prompts** make disagreement explicit without direct confrontation. | Structured reflection lowers social friction (Sigala, 2010). |
| Mixed schedules and asynchronous work habits | **Non-real-time voting and shared to-do lists** allow flexible contribution cycles. | Asynchronous collaboration theory. |
| Late dissatisfaction after confirmation | **Agreement dashboard** visualises who’s agreed or disagreed, making group consensus visible early. | Public display systems encourage shared accountability (Marlow et al., 2018). |

<img width="534" height="977" alt="8a0c89f9-b5d1-4b8f-b23e-ee704701a919" src="https://github.com/user-attachments/assets/09497918-aa40-4358-a32f-f249d0776bd3" />

---
### Phase 3: Implementation and Refinement
These insights guided three major system features:

1. **Swipe-based Preference Selection**  
   Users swipe right to express interest or left to skip, inspired by dating apps. The interface allows independent decision-making, reducing bias and surfacing disagreement through quick discussion prompts.  
   *Theory link:* Encourages lightweight participation and reduces social pressure.

2. **Shared Map & Real-Time Route Visualisation**  
   The shared itinerary and map update in real time as plans change. This keeps all members aware of progress, prevents mismatched expectations, and reduces logistical confusion.  
   *Theory link:* Based on public display systems that foster shared situational awareness.

3. **Comment Feature**  
   Allows users to leave short feedback and reviews for destinations after trips, extending collaboration into reflection and evaluation.  
   *Theory link:* Supports reflective learning and accountability in group settings.
<img width="916" height="1241" alt="e04343e3-52e8-4d8c-97d1-5f0b406aff3e" src="https://github.com/user-attachments/assets/4b961caa-ce79-4cb5-921f-6d5d2a909446" />

---

### Phase 4: Reflection and Limitations
Cotrip demonstrates how *asynchronous communication* and *visible consensus* can enhance small-group collaboration without requiring constant real-time coordination.  
However, several **limitations** remain:
- Votes and chats are currently stored in `localStorage` only — future versions will integrate real-time sync (e.g., Firebase).  
- Accessibility improvements are needed for screen readers and haptic feedback.  
- The current dataset is Brisbane-centric and should expand to other cities.

## Team Contributions

Our project was collaboratively developed by **Team Frame8** for DECO3500.  
Each member contributed across research, design, development, and evaluation, with overlapping responsibilities during prototyping and testing.

| **Team Member** | **Primary Roles** | **Key Contributions** |
|------------------|-------------------|------------------------|
| **Haotian Wang** |  *Project Lead & Frontend Developer* | Coordinated project direction and documentation. Implemented React components (`JourneyMap`, `TodoList`, `DestinationSelection`) and handled localStorage data logic. Managed GitHub repo and Wiki deployment. |
| **Zhuoheng Huang** |  *UX/UI Designer* | Designed low- and mid-fidelity prototypes in Figma. Created interaction flows for swipe-based voting and shared map views. Defined visual language and UI component library. |
| **Yunze Lan** |  *User Researcher & Evaluator* | Conducted contextual inquiries, interviews, and diary studies. Synthesised user insights through affinity mapping and contributed to evaluation report and usability testing. |
| **Mertina Xie** |  *Backend & Technical Support* | Supported local environment setup and data handling logic. Assisted with Google Maps API integration and coordinated testing between front-end builds. |
| **Ernest Liang** |  *Content & Promotion Lead* | Developed conference poster, social media promotional materials, and teaser video. Wrote microcopy and onboarding content to ensure tone consistency. |

> **Collaborative note:** While tasks were distributed, all members participated in ideation workshops and usability testing sessions, ensuring shared ownership of key design decisions.

## Reference
Zhou, K., Xu, H., Li, S., & Wang, X. (2018). *…* In *Proceedings of …* (pp. …). https://doi.org/10.1145/3191759

Smith, A., Johnson, B., & Lee, C. (2018). *…* In *Proceedings of …* (pp. …). https://doi.org/10.1145/3272973.3272993

Chen, Y., & Zhang, W. (2022). *…* *Applied Soft Computing*, **124**, Article 109716. https://doi.org/10.1016/j.asoc.2022.109716

Liu, J., & Zhao, H. (2024). *…* *Expert Systems with Applications*, **274**, Article 125412. https://doi.org/10.1016/j.eswa.2024.125412

Garcia, M., & Zhou, L. (2023). *…* *IEEE Transactions on …*, **XX**(X), pp. xx–xx. https://doi.org/10.1109/10521794
