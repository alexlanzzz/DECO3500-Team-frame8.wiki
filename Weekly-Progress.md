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

# Week 11
This week we conducted CoTrip Walkthrough Evaluation. The aim was to assess the social and mobile concepts in our prototype, especially how well our prototype supports collaboration, communication, and decision-making in mobile context.

### Scenario 1 — Individual Preference Selection (Swiping Cards)
**Goal:** Observe how users interpret personal progress before collaboration begins.

**Setup:** Participant swipes through cards to pick preferred destinations.

**Prompt:**
“Please swipe through and select a few places you’d like to visit. Imagine that your teammates are doing the same thing separately right now.”

**Follow-up Questions (optional):**
“If the system displayed your teammates’ selected spots before you begin, would that make it easier to coordinate or bias your own choices?”
“Would you want to see others’ choices in real time, or later as a summary?”

### Scenario 2 — Choose Activity (Visible Collaboration Point)
**Goal:** Evaluate awareness and coordination through synchronous visibility.

**Setup:** Show activity-selection page where the user can see teammate icons and progress (e.g., “Friend D + You”).

**Prompt:**
“Now it’s your turn to choose an activity. You can see that your teammate has already selected one.”

**Follow-up Questions (optional):**
“Would seeing your teammate’s progress earlier make the experience feel more collaborative, or more competitive?”
“When you see that your teammate has already made a choice, how does that make you feel — more motivated, or more pressured?”

### Scenario 3 — Agreement Page (Conflict & Confirmation)
**Goal:** Test how users identify and resolve asynchronous disagreements.

**Setup:** Show Agreement screen with “Confirmed” and “Not Confirmed” tabs.

**Prompt:**
“Imagine you just logged in and saw these updates from your teammates. Please go through the items and decide what you’d like to confirm, reject, or comment on.”

**Follow-up Questions (optional):**
“Do you feel that the everyone-must-agree rule helps your team collaborate better, or does it make decision-making slower or more complicated? What’s your thought?”

### Scenario 4 — Reviewing Plan History (Version Awareness)
**Goal:** Understand whether users can reconstruct the evolution of a shared plan.

**Setup:** Show the Travel Plan History panel

**Prompt:**
“You open the trip plan and notice there’s a new version. Explore the history and try to understand what changed.”

**Follow-up Questions (optional):**
“When you see this version history, does it make you feel more aware of your teammates’ activities — or more confused about what’s going on?”
“Does this kind of ‘activity trace’ make you feel closer to your teammates, or more detached?”
“How much do you think you need to know about every small change other people make?”

### Scenario 5 — Map & Chat (Location + Presence Awareness)
**Goal:** Evaluate how spatial context and communication integrate.

**Setup:** Show map with teammate avatars and open the chat overlay.

**Prompt:**
“Imagine your teammate is currently in Brisbane and has just sent this message. Please respond or take any action you think is appropriate.”

**Follow-up Questions (optional):**
“How does seeing your teammate’s live location or movement make you feel — more connected, or more monitored?”
“Would you want to keep this kind of real-time visibility on all the time, or only in specific situations?”
“If you were travelling in different cities, how might this feature change the way you coordinate?”

### Scenario 6 — Trip Summary & Sharing (Social Visibility & Audience Awareness)
**Goal:** To explore how users perceive social visibility, self-presentation, and audience boundaries when sharing collaborative trip summaries on social platform or with friends.

**Setup:** Show the summary screens, and click the share button.

**Prompt:**
“These are automatically generated trip summaries from your journey. The summary can be shared.”

**Follow-up Questions (optional):**
“What motivates you to share (or not share) these summaries?”
“Would you prefer to have control over what is included before sharing?”

**Summary Questions (optional):**
“Throughout the trip-planning process, did you feel that your personal preferences were acknowledged and respected by the system and by your teammates’ actions?”

## Here is the feedback for our prototype
### Scenario 1
**feedback：**
**1. Lack of Clarity on Selection Purpose**
* Observation: The user was initially confused about the goal of the selection process. The header says "Brisbane," but the first card was a specific "Sunnybank Hotel."
* User's Thought Process: "What am I selecting right now? Am I choosing the final hotel for our Brisbane trip? Or am I just indicating a preference for a type or style of place, which the system will use to make a final recommendation later?"
* Suggestion: Implement clearer subheadings to manage user expectations. For example, adding a title like "Choose potential stays" or "What's your accommodation style?" would provide much-needed context for the user.

**2. Unclear UI Interactivity and Missing Features**
* Non-Clickable Labels: The user attempted to tap the "Not interested" and "Interested" text labels at the bottom of the screen, assuming they were buttons. They discovered the labels are purely informational text, which was not immediately obvious.
* No "Undo" Function: The user expressed significant concern about making a mistake. "What if I accidentally swipe the wrong way on a place I love?" The lack of an Undo button for an irreversible action like this creates anxiety and lowers user confidence. Adding this feature would provide a crucial safety net.

**3. Abrupt Content Transitions and Confusing Wording**
* No Category Indication: The user felt disoriented when the card content suddenly switched from hotels to restaurants without any transition or warning. This created confusion: "Are we choosing food now? How many are we supposed to pick? What category is next after this?"
* Misleading Confirmation Text: In a group travel context, the confirmation text "Added to your trip" feels too definitive and authoritative. It made the user feel as though their single swipe was making a final decision for the entire group, which created pressure and a hesitation to swipe "Interested."

**4. Lack of Social Context and Group Dynamics**
* An Isolated Experience: The user felt the process was "lonely" because it lacked any social element. They were unable to see their friends' choices or preferences.
* Desire for Social Cues: The user strongly wished for features that would show social context, such as a small indicator on the card saying, "3 of your friends also liked this." This would make the experience more engaging and collaborative.
Strong Opposition to Pre-Selection Bias: The user was adamant that they should not see their teammates' choices before making their own selections.
* Reasoning: "If I see that my friends have all picked an expensive option, I might feel social pressure to agree with them to avoid being the odd one out, even if I personally prefer a cheaper alternative."
* Ideal Flow: The user proposed a "Blind Vote First, Reveal Second" model. Each person should first go through the selection process independently and without bias. Afterward, the app should present a summary page that highlights the overlaps and common preferences among the group. This allows for honest individual input followed by effective group collaboration.

**What to Keep and Build Upon**
* Intuitive Core Interaction: The swipe-left/swipe-right mechanic requires zero learning curve. It's fast, fluid, and satisfying.
* Visual-First Design: Prioritizing large images is the right choice. It allows for quick, emotional decision-making, which is perfect for this stage of planning.
* Clear Progress Indicator: The "X/20" counter is a small but critical feature that manages user expectations and motivates them to complete the task.
* Excellent Content Variety: The mix of accommodations, dining, and activities demonstrates the app's comprehensive value proposition from the very beginning.

### Scenario 2
**Feedback**
1. The turn-based activity selection felt like a fun and engaging way to collaborate in real time.
2. Requiring everyone to be online at the same time seemed unnecessary. Asynchronous contribution could maintain progress flexibility and reduce coordination pressure. I think the system could define different planning phases? For example, once everyone finishes swiping, the plan could automatically transition into a to-do list createtion state.
3. When selecting activities based on locations, additional contextual details or short recommendations would help me make more informed decisions.
4. When selecting activities based on locations, it might be more interesting not to see which location is being chosen. This brings surprise and fun. (I know it conflicts with the previous point, I just think it can be fun)
5. I think seeing my teammates making a decision is more motivated. I wouldn’t say I feel stressful.

**Analysis**
* The turn-based interaction successfully creates a sense of shared presence and lively group engagement.
Switch to a asynchronous interaction. Introduce a phase-based transitions to allow flexible participation while keeping collective progress visible.
* Offer access to the location detail page or provide recommendation for the activities.
* Create a new “game mode” option for teams: allow teams to toggle whether they can see which locations or activities others have selected. Hiding choices might add surprise, curiosity, and playful competition to the collaboration process.

### Scenario 3
**Feedback**
1. The Confirmed / Not Confirmed separation made it easy to notice which destinations still lacked full agreement. The red and green headers clearly communicated status at a glance.
2. The “everyone-must-agree” rule felt fair but sometimes restrictive. When one teammate hadn’t voted yet, progress stalled even if others already confirmed. A threshold-based rule like “3 of 4 agree” might keep momentum.
3. The lightweight comment area and quick phrases (“Too far”, “Too expensive”) lowered the barrier to give feedback, but since comments aren’t synced across devices, I wasn’t sure if others would actually see them.
4. Switching between the two tabs caused me to momentarily lose context about which locations I had just acted on; a small transition cue or a summary counter would help me track decisions.
5. I appreciated seeing my own confirmations instantly update to the Confirmed tab—it gave a sense of closure—but I wished I could also preview others’ reasons to understand group sentiment.
6. The page encouraged reflection rather than impulse; asynchronous disagreement resolution worked well conceptually, though lack of live updates limited collaboration realism.

**Analysis**
* The Agreement Page effectively visualises group consensus and exposes unresolved conflicts through the Confirmed / Not Confirmed tabs, fulfilling its goal of highlighting asynchronous disagreements.
* However, the strict “everyone-must-agree” logic—hard-coded to total participant count—can slow convergence. Introducing a configurable threshold or visual indicator of partial consensus (e.g., 3 / 4 agreed) would make decision-making smoother.
* The built-in quick-comment feature successfully supports low-effort communication, aligning with asynchronous-collaboration theory, but needs persistent or shared storage to convey peer awareness.
* Improving continuity between tabs (context memory) and adding feedback visibility would enhance collective confidence and speed of resolution.

### Scenario 4
**Feedback**
1. Fun/Interesting way to present past travels
I think this page and presentation is a good option to give the users an option to view their past travels in a timeline fashion, and it feels satisfying to literally look back on my past plan iterations in a neat, chronological order.
2. Better separation or a Larger Overview would be appreciated
As the page is right now, the cards themselves are quite big, and I need to scroll down for quite a bit before I reach the next phase/version of a trip plan, which can get confusing or frustrating when trying to compare plan versions as a whole. I think each plan version could be condensed into a card for easier comparison, or the current location cards could be shrunk, or just give us a way to shrink the view to take in more at a time.
3. Would be nice/better to have more information on the page for each major event/trip
The cards and all are nice, but I would appreciate if more details could be given on each card or on the background of the page. This could include highlighted comments from the discussions, locations/topics that were voted out, etc. This makes the reasoning behind certain decisions and plans much more easy to inspect and understand in the future when looking back and consulting these records.
4. Needs another, faster way to navigate & go across the page
Literally scrolling through the records was fun, but given how many events there were it became a bit tiresome after a while. A feature should probably be added for convenience to allow users to navigate the page faster and better, like a separate draggable bar, or a date picker. 
5. Would appreciate ability to add my own notes to the journey page
Allowing users to add their own comments or notes here only feels natural, and I think it would be an excellent feature to finish this section off with. These could just be simple Post-It style notes on the side of a card/plan label, and allowing users to leave their thoughts in simple notes or comments in this journey overview page will make looking back and analysis a lot better, and customizable.

**Analysis**
* The “My Journey” section is a relatively satisfying and satisfactory way to present the user’s past travel plans, in an interesting and eye-catching manner
* Given the purpose of this page is to allow users to view and see their past plans, more information and context can & should be given that could inform them better on the reasons & circumstances past decisions were made, for them to learn from. Like discarded events, the results of votes, important comments/messages in their discussions, etc.
* The page needs a better, faster way to navigate. This can be achieved by redesigning the UI to make the locations smaller, able to fit more on the screen and being presented in a way to make them more comparable, or an enhanced page navigation method like a smaller & more convenient master slider to quickly traverse the page, or a date input to allow users to jump to a specific record or time.
* We can/should allow users to add their own notes or additions to the timeline, to allow them more convenience in both making commenting easy as well as expediting analysis thought processes, but also to give them another way to interact with the page, and thus give them a sense of control and personalization over viewing, comparing and pondering about their past travel plans


### Scenario 5
**Feedback:**
1. Clear Trip Structure through Time Labels
I like how the map clearly shows all planned destinations with time labels. It gives me a strong sense of structure — I can easily see where I am in the trip and what’s coming next.
2. Reduced Anxiety through Live Teammate Avatars
The live teammate avatars are really helpful. When we are not together, I can still see where everyone is, which makes me feel less anxious and more connected. I can easily find them after we finished different scenes and want to gather together again. Also we won’t be afraid of getting lost anymore. 
3. Natural Integration of Chat and Map
The chat overlay works okay with the map, it feels natural to send a message while seeing everyone’s positions, I don’t need to get out to another chating app to send message to my friends. However, I think I might prefer chating in daily chating apps, rather than in this map page. And the only need of chating in this map page might be just seeing where each other are at, but chatting here might not be neccessary.
4. Limited Usefulness of Route Filters
The filters for “Fastest Route”, “Scenic Route”, and “Free Route” look nice, but I didn’t find them very useful during the trip. When I’m in a hurry or I don’t know whether I have time for the next stop, I don’t really have time to switch between route types. And I might not know how to take buses there, or drive a more scenic route. I prefer to get to next stop faster and on time.
5. Need for Travel Mode and Timing Support
In real travel situations, I might feel stressed about timing — for example, if I’m behind schedule or don’t know which bus to take to the next location. Having the route visible helps, but I would also want some travel mode suggestions or timing guidance.

**Analysis:**
* Overall, the feature successfully creates a sense of awareness and coordination between teammates. Seeing everyone’s live positions reduces uncertainty and builds group presence, especially when members are at different places.
* The timeline and route visualization make the plan feel concrete and easy to follow. However, route filters might not be meaningful when users are short on time or focused on reaching the next stop. Adding contextual travel tips — like transport mode, estimated duration, or real-time traffic — could make the experience less stressful and more actionable.
* Also, the chat maybe can just be simple chat box, or simpler function like adding an emoji to friends’ current location, letting they know we are good right now, etc. But it’s okay at this point, we can still leave quick messages in the chat box, but for real communication I prefer to use our own chatting app.

### Scenario 6
**Feedback**
1. I really like the idea of having a final summary — it gives a nice sense of closure after the trip. Being able to share it on social media makes it feel more complete and meaningful.
2. It looks like a static dashboard right now. May be a vertical scroll where things animate as I move down the page, or a left/right swipe to flip through would be better.
3. It would be amazing to have a route replay feature, where the route line moves across the map showing all the places we’ve been, it kind of lika Google Maps Timeline. I think that would look really cool, and honestly, that kind of visual might motivate me to share it on social media.
4. Yeah, I’d also appreciate having more control over what gets shared, just like I can select which section to show in Apple Health.
Once the 10 selection is completed, the page doesn’t jump to the bottom for me to click the next step, which makes me confused.
It’s great that I can see the list below, so that I can decide other activities based on that.

**Analysis**
* The summary page effectively motivates user to share the experience, but its current layout could be made more dynamic and engaging. We should reframe the summary layout as a story-like sequence.
* Build a travel route replay feature that visualises all visited locations and the path on a map.
* We should allow users to control what’s included in the shared summary, which would enhance privacy awareness and trust.
* After completing all 10 selections, the page should automatically scroll to the buttom to show the button for the next step to improve flow and reduce confusion. The to-do list review page might not be necessary. We can edit to-do list directly in the selection page.

## Evaluation Summary and Future Directions
Evauation Summary and Future Directions
To evaluate CoTrip as a social and mobile collaboration concept, we summarised six scenarios and conducted walkthrough sessions. Each scenario focused on how the system mediates group awreness, contribution balance, and shared decision-making across mobile contexts.

Users often struggle to maintain a shared understanding of what individual actions meant. One participant remarked that they were unsure whether swiping “interested” indicated personal perference or a collective decision. Other found it confusing when switching between “confirmed” and “not confirmed” states. Future versions should introduce explicit stage markers  markers like “Exploring”, “Agreed”

We should also keep the system asynchronous but connected. Users appreciated flexibility to participate at their own pace. One session shows that “Requiring everyone to be online at the same time seemed unnecessary”. Coordination often occurs across time rather than in real life in the social nature of mobil interaction. Future iterations could implement phase-based asynchronous workflows that maintain awareness of group progress and support individual autonomy.

Users might need stronger social presence and awareness. The first scenario shows that early stages of planning might make users feel “lonely”, which reduces emotional engagement and the sense of collaboration. Users want to see what teammates had selected or how others reacted. We could integrate social indicators (e.g., avatars, reactions, small activity dots), which could foster a feeling of co-presence without introducing social pressure.

The current agreement logic is also perceived as too rigid. According to scenario 3 walkthrough, “The ‘everyone-must-agree’ rule felt fair but sometimes restrictive”. This kind of consent might slow planning progress unnecessarily. We might consider a more flexible consensus mechanisms that still prserve fairness. Future development could visualise degrees of agreement (e.g. “3 of 4 agreed”) to sustain momentum.

The trip summary is a great concept for users to share their interesting experience, but current form is static and impersonal. “I would be amazing to have a route replay feature”, this comment reveal that users might want a richer, participatory reflection. We could reframe the summary as an interactive storytelling feature, which would strengthen shared group memory and motivation to share journeys socially.