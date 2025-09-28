# Week 3
This week, I focused on identifying problems and opportunities in the collaborative trip planning domain through literature review. One of the most important findings for me came from the CollaboPlanner study, which demonstrated that public displays can effectively encourage discussion (Tokunaga, Marlow, & Carter, 2018). I realised that this technique could be valuable for enabling groups to better leverage and integrate opinions from each member.

From the Xavi system, I also learned that trip planning should not only be about selecting destinations, but also about shaping a smooth flow of experiences (Nomiyama et al., 2018). This inspired me to think about how our product might use automation to generate seamless routes based on user preferences, rather than just piecing together isolated points of interest.

Reference:
Nomiyama, M., Takeuchi, T., Onimaru, H., Tanikawa, T., Narumi, T., & Hirose, M. (2018). Xavi: Travel planning system based on experience flows. Proceedings of the ACM on Interactive, Mobile, Wearable and Ubiquitous Technologies, 2(1), 27. https://doi.org/10.1145/3191759

Tokunaga, N., Marlow, J., & Carter, S. (2018). CollaboPlanner: Integrating mobile phones and public displays for collaborative travel planning. In Companion of the 2018 ACM Conference on Computer Supported Cooperative Work and Social Computing (CSCW ’18 Companion) (pp. 25–28). ACM. https://doi.org/10.1145/3272973.3272993

# Week 4
I was responsible for preparing several key sections of our design proposal presentation, including the 
* Key Research Findings
* Design Opportunities
* Initial Concepts
* Project Timeline
* Discovery Objectives
I connected insights from literature with our team's design direction.

From the CollaboPlanner study, I reinforced the idea that shared displays can facilitate group collaboration and discussion, which directly inspired our approach to creating features that make personal preferences visible to everyone (Tokunaga, Marlow, & Carter, 2018). Additionally, I reviewed research on Yahoo! Trip Planner, which highlighted that users value efficiency, time savings, and improved task effectiveness, but sustained engagement also relies on personalisation, social recognition, and trust in user-generated content (Sigala, 2010). This finding broadened my understanding: designing for collaboration is not only about functionality, but also about ensuring users feel recognised and emotionally engaged.

References:
Sigala, M. (2010). Measuring customer value in online collaborative trip planning services. International Journal of Hospitality Management, 29(2), 327–334. https://doi.org/10.1016/j.ijhm.2009.10.007
Tokunaga, N., Marlow, J., & Carter, S. (2018). CollaboPlanner: Integrating mobile phones and public displays for collaborative travel planning. In Companion of the 2018 ACM Conference on Computer Supported Cooperative Work and Social Computing (CSCW ’18 Companion) (pp. 25–28). ACM. https://doi.org/10.1145/3272973.3272993

# Week 5
In Week 5, after presenting our design proposal, I realised that some of our early interview participants did not align well with our target users (university students). This meant that several of our previous insights were not fully reliable. To address this gap, I conducted two additional interviews with more representative participants.

From these interviews, I identified two critical issues: first, group organisers often struggle to balance different members’ standards and preferences; second, they face inefficiency because they need to switch between multiple platforms to collect information. 

Haotian, Yunze and I discussed potential interaction types and user flows. We were inspired by dating apps, where users swipe left or right to make decisions quickly. Translating this into our project, group members can swipe on destinations: if all agree, the location is automatically added to the plan; if not, it moves into a discussion space where members can comment—possibly anonymously—on their choices.

# Week 6
I independently created the first version of our prototype and then integrated it with the user flow that Haotian had designed. We evaluated how well the interface aligned with the flow and to identify potential gaps. Through our discussion, we assessed which functions should be retained in the prototype and which ones required refinement or removal. Next step I will refine the prototype based on our discussion. I release the pages to our technical team, so they might start to develop some function based on the design.
<img width="1574" height="1390" alt="image" src="https://github.com/user-attachments/assets/f3aa33fc-2714-4eaf-b759-78364e09bb6f" />

# Week 7
This week, I focused on developing the Destination Selection page. I implemented the left-right swipe interaction and connected it with the Google Places API to fetch key information such as images, place names, descriptions, ratings, and addresses. I also built the Destination Detail page, integrating the same API content and linking it to a Comment submission page, so users can leave feedback on locations. The information of the selected places will be stored in local storage.

One key issue I encountered was that the Google Places API does not provide reliable data on the average price per person for attractions. At the moment, I used a placeholder value of 50 for all locations. This limitation needs to be addressed in the future, either by finding an alternative data source or by refining how we display cost-related information.

<img width="330" height="712" alt="image" src="https://github.com/user-attachments/assets/82fda9f6-799f-45e6-b958-786129e96133" />
<img width="329" height="712" alt="image" src="https://github.com/user-attachments/assets/ddd4b5ef-894a-43da-ae1b-1c1b6556a2cb" />
<img width="324" height="712" alt="image" src="https://github.com/user-attachments/assets/79f05a8f-096c-4ec5-af78-9ae8d532c241" />
<img width="330" height="709" alt="image" src="https://github.com/user-attachments/assets/6b274fed-9656-492a-8510-51fed4736a6d" />
<img width="327" height="707" alt="image" src="https://github.com/user-attachments/assets/e076d250-c87e-4bdc-9a2d-47ac36436079" />
<img width="329" height="707" alt="image" src="https://github.com/user-attachments/assets/583741d3-c40a-453c-ba01-e29265d5051d" />
<img width="327" height="706" alt="image" src="https://github.com/user-attachments/assets/ad76e0a3-aced-4a41-adab-286eb7410aba" />

# Week 8
This week, my main responsibility was to help reorganise our research findings into a structured function design. By linking each feature directly to the concepts and evidence from our earlier studies, I realised how much easier it became to explain our design rationale in a clear and convincing way. This process also gave me a deeper appreciation of the importance of grounding design decisions in research, rather than treating functions as isolated ideas.

On the technical side, I had to deal with the risk of our Google Places API key being misused. To protect the project, I temporarily replaced live data with mock data for testing. While this limited the realism of our prototype, it also ensured stability and allowed us to continue development without interruption. This experience reminded me that technical reliability and security are just as crucial as design creativity. I learned that sometimes we need to make pragmatic compromises, and I now see how mock data can be a useful tool for early-stage testing before full integration.

# Week 9
Added a chat feature in map view. So the teammates can communicate to each other during their trip.