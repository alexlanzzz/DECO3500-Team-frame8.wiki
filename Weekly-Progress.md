# Week 3 – Problem Identification
This week, our team focused on identifying key problems within the domain of collaborative trip planning through a literature review. We collected insights from academic papers and synthesised them into a set of pain points relevant to our target users (university students).
<img width="1311" height="529" alt="image" src="https://github.com/user-attachments/assets/16b97cec-ebc3-40e2-87b4-cbf3874e7a1e" />
**Problems identified:**
* Minimising travel costs while maximising satisfaction and reducing environmental impact.
* Difficulty accommodating multiple needs and preferences within a group.
* Hard to manage shared budgets transparently.
* Information overload: too many travel services, fragmented across different sources.
* Lack of personalisation: existing tools mainly provide generic, popular recommendations.
* Poor support for negotiation and consensus building within groups.
**Design opportunity:**
We identified a potential opportunity for a system that can automatically or collaboratively narrow down available options. This could help groups efficiently reduce complexity while integrating diverse preferences.

# Week 4 - Finalising Design Proposal
This week, our team finalised the Design Proposal Presentation slides. We consolidated insights from literature, interviews, and observations into a coherent narrative that framed our problem space and initial concepts.

**Key outcomes:**
* **Domain Understanding:** Highlighted the scope (collaborative trip planning for university students), key research findings, and visual representation of pain points.
* **Design Opportunities:** Defined directions such as real-time co-editing, personalised plans, and social connection features.
* **Initial Concepts:** Proposed a preference-based route generator with social collaboration and a real-time group planning tool with shared preferences.
* **Personas:** Developed two personas – the budget-oriented organiser and the efficiency-oriented techie.
* **Existing Solutions Critique:** Analysed Google Trips and TripAdvisor, identifying gaps in collaboration, preference integration, and social interaction.
* **Process Plan & Next Steps:** Outlined a timeline from user research (Week 5–6) through to prototype development and tradeshow.

# Week 5 - Proposal Presentation & Feedback
This week, we presented our Design Proposal and received feedback from tutors. We realised that some of our initial interview participants were not fully aligned with our target user group (university students planning group trips). This raised concerns about the reliability of the early insights.

After the presentation, Zhuoheng Huang conducted two additional interviews with students more representative of our target audience. From this, a clear pattern had shown up:
* Difficulty in balancing preferences and standards.
* In efficient process: Organisers often need to switch across multiple platforms.
* Users would require collaboration, but they don't need real-time collaboration.

Based on these insights, we brainstormed an alternative interaction model inspired by dating apps:
* Each participant can swipe left or right on destinations or activity options. If all group members express interest in the same place or activity, it is automatically added to the shared trip plan. if consensus is not reached, the option moves into a discussion interface, where members can leave comments explaining why they want or don't want to go.

In next step, we will develop a clear user flow and start prototype our product. Haotian Wang and Zhuoheng Huang will mainly lead the design work, as they have stronger interaction design expertise, while the other members will research technical feasibility and explore suitable methods for development.

# Week 6
This week Zhuoheng have completed the first version of the prototype, which now can be used to test interactive logic. Haotian developed a user flow chart with his idea, and had a discussion with Zhuoheng, they combine the ideas, identified logical gaps and planned improvement for the next iteration.
<img width="2160" height="1804" alt="image" src="https://github.com/user-attachments/assets/8a7675b1-4f9e-40d4-a645-cea82c9a846c" />
Next step we will refine and beautify the prototype.

The technical team has done some feasibility research. We decided to use Android Studio as the main development platform. An initial front-end demo has been created.

# Week 7
Zhuoheng worked on the Destination Selection, Destination Detail and Comment features this week:
* Developing the Destination Selection page, implementing the left–right swipe interaction. The information of selected destination will be stored in local storage.
* Connecting the page with the Google Places API to fetch information such as images, place names, descriptions, ratings, and addresses.
* Building the Destination Detail page, which displays the API content and links to the comment submission page, allowing users to leave feedback on visited locations.
* Designing and implementing the Comment Page, allowing users to write reviews on destinations, with support for submitting feedback after visits.

One key issue Zhuoheng encountered was that the Google Places API does not provide reliable data on the average price per person for attractions. At the moment, He used a placeholder value of 50 for all locations. This limitation needs to be addressed in the future, either by finding an alternative data source or by refining how we display cost-related information.

<img width="330" height="712" alt="image" src="https://github.com/user-attachments/assets/82fda9f6-799f-45e6-b958-786129e96133" />
<img width="329" height="712" alt="image" src="https://github.com/user-attachments/assets/ddd4b5ef-894a-43da-ae1b-1c1b6556a2cb" />
<img width="324" height="712" alt="image" src="https://github.com/user-attachments/assets/79f05a8f-096c-4ec5-af78-9ae8d532c241" />
<img width="330" height="709" alt="image" src="https://github.com/user-attachments/assets/6b274fed-9656-492a-8510-51fed4736a6d" />
<img width="327" height="707" alt="image" src="https://github.com/user-attachments/assets/e076d250-c87e-4bdc-9a2d-47ac36436079" />
<img width="329" height="707" alt="image" src="https://github.com/user-attachments/assets/583741d3-c40a-453c-ba01-e29265d5051d" />
<img width="327" height="706" alt="image" src="https://github.com/user-attachments/assets/ad76e0a3-aced-4a41-adab-286eb7410aba" />

Haotian Wang focused on building the Home Screen and the "Create a New Trip" flow. What has been done:
* Home Screen: displays recent trips, exploration suggestions, and access to the trip route view.
* Designing the destination city selection as the first step in creating a trip.
* Implementing the date selection (start date and end date) and privacy settings (Public, Friends, Private)
* Creating the invite friends feature.
* Linking his components with Destination Selection page, ensuring the workflow between starting a new trip and selecting destinations is seamless.
<img width="332" height="711" alt="image" src="https://github.com/user-attachments/assets/b07b6c58-674b-4e2c-8a27-cb09f63bbefe" />
<img width="329" height="707" alt="image" src="https://github.com/user-attachments/assets/daf4256b-8d63-4857-abfb-624ee28b3115" />
<img width="327" height="708" alt="image" src="https://github.com/user-attachments/assets/d968a00d-8aa7-42c0-954d-c9ab9f235a14" />
<img width="324" height="706" alt="image" src="https://github.com/user-attachments/assets/0b85bfca-49b2-496f-862c-0b3ff46d8b2a" />

Yunze Lan developed the Trip Overview (My Journey) page, which displays all destinations that have been selected in the Destination Selection process:
* Implemented Functionality to retrieve data from local storage and dynamically add the chosen destinations into the overview.
* Ensured the page is consistent with the overall navigation structure, connecting smoothly with the Home Screen.
* Replaces the static map placeholder with a dynamic Google Map showing journey locations. 
* Implements geocoding, caching, and error handling for map display. Updates related styles and manages map state using React hooks.
<img width="435" height="654" alt="image" src="https://github.com/user-attachments/assets/8f011502-9bbd-4f78-b5b6-61eeb5e1365d" />
<img width="427" height="662" alt="image" src="https://github.com/user-attachments/assets/ea97cd46-5a75-418e-958b-6cb86e922506" />

Mertina worked on the Trip Overview （My Journey） and Timeline pages this week：
* Creating a timeline interface that lists destinations by time (e.g., “8:00 am City Botanic Garden”), with options for users to add comments after visiting.
* Developing the map view, where all selected destinations are displayed and automatically connected by route lines.
* Ensuring that the map dynamically updates when new destinations are added, providing a visual overview of the journey.
Mertina mentioned some uncertainty about whether to continue building with React or to migrate the code into Android Studio or JavaScript. At this stage, images for the timeline items have not yet been added, and further UI polishing is needed.
<img width="1170" height="2532" alt="Weixin Image_20250916094718_726" src="https://github.com/user-attachments/assets/348b744f-5118-4873-8dae-880ddd8e537f" />
<img width="361" height="781" alt="image" src="https://github.com/user-attachments/assets/6f1eed88-9639-4b78-8219-048416e56395" />
<img width="360" height="781" alt="image" src="https://github.com/user-attachments/assets/b8d10938-c5d6-4ced-b243-9c8f841c86e5" />

Both Yunze Lan and Mertina Xie worked on versions of the Trip Overview page, leading to duplicated work. This revealed a lack of transparency and communication within the team. The overlap highlighted the need to coordinate tasks more clearly and ensure everyone is aware of each member’s responsibilities.

# Week 8
**Haotian Wang & Zhuoheng Huang**
* Reorganised the research findings into a clear function design, linking concepts directly with design features.
* Structured the documentation so that functions are tied to our research basis, ensuring the team can clearly explain the design rationale without needing to search for references during presentations.
<img width="3525" height="1811" alt="DECO 3500_2" src="https://github.com/user-attachments/assets/8c17c123-dddc-4e42-a67c-dff7e7f44ced" />
<img width="5953" height="2826" alt="DECO 3500" src="https://github.com/user-attachments/assets/1d3425ec-cca7-4e5c-b79c-138cb0bed02d" />

**Ernest Liang**
* Developed the Agreement Page.
* Initially faced challenges debugging due to the complexity of data being passed from other pages.
* Rewrote parts of the data structure to simplify the process, and successfully implemented the page’s functionality.

**Zhuoheng Huang**
* Adjusted the API integration due to the risk of the API key being misused.
* Temporarily replaced live API calls with mock data, enabling stable functionality testing without exposing sensitive keys.
* Added navigation button in agreement page to make sure the smooth navigation.
* exported the confirmed destination to local storage.
<img width="331" height="706" alt="image" src="https://github.com/user-attachments/assets/ce508cf1-dc25-4366-8f40-7f54c56bbe7c" />
<img width="325" height="710" alt="image" src="https://github.com/user-attachments/assets/36ae4d95-7247-4d36-ba65-d2aeedfd9884" />

# Week 9
**Zhuoheng Huang**
* Implemented the Trip Chat feature, allowing users to communicate in real time during the journey.
* Integrated chat into the map interface, so members can check routes while messaging.
* The chat supports continuous updates, keeping all participants aligned on plans and adjustments during the trip.
* This feature is supported by grounding in communication (Clark & Brennan, 1991), ensuring group members can quickly establish mutual understanding while travelling. It aligns with findings from CollaboPlanner (Tokunaga, Marlow, & Carter, 2018), which showed that visible, shared communication channels encourage discussion and reduce barriers. It also addresses challenges identified in groupware research (Grudin, 1994), by embedding communication directly into the planning tool, avoiding fragmentation across multiple apps.
<img width="652" height="1424" alt="Weixin Image_20250924132219_816_209" src="https://github.com/user-attachments/assets/4b4b60d2-c03c-4d9d-b282-723537e9d4b2" />
<img width="656" height="1420" alt="Weixin Image_20250924132219_817_209" src="https://github.com/user-attachments/assets/46fcdd34-d3bb-4312-b0af-ec200a22b4b3" />

# Week 10
**Haotian Wang**
* Designed and implemented a social mini-game to be placed before the Agreement Page.
* The game allows users to pick activities together (e.g., relaxing, taking photos, meeting locals, exploring the area) and visually shows their progress and choices.
* The feature encourages lightweight social engagement and collaboration before finalising trip decisions, helping users to warm up and better understand each other’s preferences.
<img width="535" height="882" alt="d5006eee3d84b276862d068250839f6b" src="https://github.com/user-attachments/assets/987d704a-4a6e-4a8f-bc1c-4043c09fc2b5" />

**Yunze Lan**
* Added time data for each destination and stored it in local storage, allowing the map page to access and display scheduled times for all trip stops.
* Developed the Trip Summary page, which presents an overview of the trip after completion. The page includes statistics such as total travel time, number of stops, and key highlights.
* Designed the initial layout for the summary interface, featuring sections like “Time Together”, “Longest Day”, and “Highlights”, to make the experience more reflective and narrative-driven. This idea builds on Sigala (2010)'s findings that emotional reflection and personalisation enhance user engagement and satisfaction.
<img width="907" height="899" alt="eb9a9b8ed2cfdb5c757d6d381679c5bb" src="https://github.com/user-attachments/assets/0b8453c4-421f-47cb-a874-2623b05c00ff" />

**Ernest Liang**
* Enhanced the discussion section of the Agreement Page by adding a set of prompt messages that users can choose from when expressing opinions.
* These prompts include common expressions such as “I’ve always wanted to visit here!”, “Not really interested in this one”, “Seems a bit too far for us”, and “The cost is a bit too high.”
* The goal of this feature is to reduce hesitation and communication barriers, helping users articulate their thoughts more easily during group decision-making.
<img width="329" height="161" alt="image" src="https://github.com/user-attachments/assets/02faf88e-5a19-4ff5-844a-747667c33603" />

**Zhuoheng Huang**
* Implemented the teammate selection function on the My Journey page, allowing users to decide which participants are joining each destination. This completes a feature that was previously designed but not implemented. This feature was developed in response to insights from previous user research, where several participants mentioned difficulties in balancing conflicting preferences among group members. By enabling selective participation for each stop, the system provides a more flexible and inclusive way to manage group travel decisions.
* Added the trip sharing function on the Summary Page, enabling users to share their completed journey via multiple platforms such as Facebook, Twitter, Instagram, WhatsApp, Email, and direct links.
* Worked on the final poster, which is now about 90% complete. The remaining task is to integrate the Evaluation results section before the trade show.
* Prepared the scenarios for the walkthrough evaluation.
<img width="326" height="709" alt="image" src="https://github.com/user-attachments/assets/9cab1172-eeb8-43c3-bb50-6b00a572aaeb" />
<img width="322" height="703" alt="image" src="https://github.com/user-attachments/assets/975e4ba8-742e-4e49-b47b-3d3ea10e97a6" />
<img width="334" height="590" alt="image" src="https://github.com/user-attachments/assets/b3d4ade4-a276-42f0-a4e6-6600236acebc" />

**Mertina Xie**
* Updated the route filter system, allowing users to choose between different navigation modes such as Scenic Route, Fastest Route, and Explore Mode.
* Added real-time member location display, showing where each participant is currently positioned on the map.
* Implemented a timeline-based location order, ensuring that destinations are displayed in chronological order according to their scheduled times.
<img width="617" height="207" alt="e002950c82008e1909cb5f79321d53e5" src="https://github.com/user-attachments/assets/b2b8b004-e4a3-4c8c-a15f-e533cc7b55df" />
<img width="566" height="990" alt="65750f2682ea93546c419421f51a8492" src="https://github.com/user-attachments/assets/d302da0e-dd7e-4c7d-9fd0-bfd09ba9732e" />

**Next Step**
All core system functions have been implemented and integrated successfully. The next step is to conduct the evaluation, where every team member will participate in testing, collecting feedback, and analysing the results.