# Memory Lane

**An AI museum memory companion that helps visitors preserve their own thoughts and reflections without interrupting the visit.**

Memory Lane was developed during a four-day university hackathon in collaboration with the State Museum of Egyptian Art (SMÄK) in Munich. The challenge was to explore how no-code and low-code AI tools could extend the museum's existing MediaGuide rather than create another standalone app.

[Explore the live prototype](https://neldosik.github.io/hacathoon/app.html) · [View the implementation repository](https://github.com/neldosik/hacathoon) · [View the final pitch deck](assets/pitch/memory-lane-pitch-deck.pdf)

> **Prototype status:** This is a concept prototype, not a production system. The public version can be explored with cached sample content; its original live AI workflow may no longer be available.

## Project at a glance

| | |
|---|---|
| **Context** | Four-day university hackathon with the State Museum of Egyptian Art (SMÄK), Munich |
| **My role** | Product concept, interaction design, Lovable UI reference, user research, prototype feedback, pitch storytelling and Q&A |
| **Team output** | Interactive browser prototype and three-minute final pitch |
| **Prototype stack** | Web Speech API, n8n, Airtable, OpenAI, HTML/CSS/JavaScript and GitHub Pages |
| **Key outcome** | Whisper Mode was highlighted by the mentor as a distinctive niche interaction |

## The challenge

Museums are very good at preserving artefacts, histories and curatorial knowledge. What often disappears is the visitor's own journey: the question an object triggered, an unexpected emotional response, or a connection to their own life.

Visitors may leave with dozens of photographs but little record of what they were thinking when those photographs were taken.

## The concept

Memory Lane is **not another AI tour guide**. It is an AI memory companion integrated into the museum's existing MediaGuide.

During the visit, visitors can quietly record or type a short reflection and save objects that matter to them. At the end, the system connects these fragments into a personalised **Museum Wrapped** containing their own words, recurring interests and a reflective question to take home.

The central idea is simple:

> The museum preserves the object. Memory Lane preserves your journey through it.

## Design principles

- **Quiet by default:** the experience should not compete with the exhibition.
- **Visitor-led:** visitors decide when to speak, type or remain silent.
- **Personal, not encyclopaedic:** AI works with the visitor's reactions instead of producing another object summary.
- **Curator-respecting:** official museum text and audio remain the primary sources of interpretation.
- **Voluntary and privacy-aware:** no continuous recording, account or personal profile is required.
- **Less is more:** the prototype focuses on one complete experience rather than a large set of disconnected AI features.

## Core experience

1. The visitor explores the museum through the existing MediaGuide experience.
2. At an object, they can whisper or type a short thought and optionally mark the object as a favourite.
3. Each reflection is associated with the relevant object and retained for the current visit.
4. At the end, AI transforms the collected fragments into a structured personal recap.
5. The visitor can view the recap as a visual Story or a calmer “My Thread” page and take it home by QR code, email or PDF.

The visitor can also finish without recording anything. In that case, the system does not invent a story for them.

## Prototype walkthrough

### 1. Join voluntarily

Visitors first learn what the feature does, what data is processed, and can continue without recording.

<img src="assets/prototype/01-welcome-and-consent.png" width="420" alt="Memory Lane welcome and consent screen">

### 2. Capture a thought in context

Each reflection is connected to the object in front of the visitor. They can speak softly or use text input.

<img src="assets/prototype/04-whisper-mode.png" width="420" alt="Whisper Mode recording a reflection about a museum object">

### 3. Rediscover the visit in their own words

The AI connects fragmented reactions without replacing the visitor’s voice.

<p>
  <img src="assets/prototype/06-in-your-own-words.png" width="390" alt="AI recap preserving a visitor quote">
  <img src="assets/prototype/07-personal-thread.png" width="390" alt="Personal museum visit thread">
</p>

### 4. Take the memory home

The recap can be carried inside a QR link without requiring a visitor account or permanent visit database.

<img src="assets/prototype/08-qr-takeaway.png" width="420" alt="QR code carrying the personal museum recap">

## Exploratory user research

We conducted short, informal interviews with six museum visitors from their 20s to their 50s. The conversations explored how visitors remember museum experiences, whether they record or share their thoughts, and how they responded to the concept.

![Summary of six visitor interviews](assets/research/visitor-interview-summary.png)

Key findings included:

- All six participants felt that a substantial part of a museum visit is quickly forgotten.
- Several participants valued a short personalised recap, especially as a way to remember or share thoughts with friends and family.
- Social-media sharing was not universally attractive, so it should not be the product's primary value proposition.
- One visitor did not feel comfortable speaking to a device, supporting text input as an equal interaction path.
- A visitor raised concerns about providing an email address, strengthening the case for an account-free QR takeaway.
- One participant preferred a traditional museum experience, reinforcing that Memory Lane should remain optional and unobtrusive.

These interviews were exploratory rather than statistically representative, but they helped reveal both the appeal and the limits of the concept.

| Research insight | Design response |
|---|---|
| Some visitors felt uncomfortable speaking to a device | Kept text input as an equal alternative |
| Email collection raised privacy concerns | Added an account-free QR takeaway |
| Social sharing was not universally attractive | Positioned personal reflection—not Instagram—as the main value |
| One visitor preferred an undisturbed traditional visit | Made Memory Lane optional and quiet by default |
| Visitors quickly forgot parts of their museum experience | Kept the post-visit personal recap as the core feature |

## Technical overview

The final prototype is a static browser application built with HTML, CSS and JavaScript and deployed through GitHub Pages. The public implementation uses real object information and images from 22 objects in the SMÄK Highlights Tour.

```mermaid
flowchart TD
    A["Visitor speaks"] --> B["Browser Web Speech API"]
    B --> C["Reflection text + object ID"]
    D["Visitor types"] --> C
    C --> E["n8n webhook"]
    E --> F["Airtable: 22 curated objects"]
    F --> G["Prompt assembly + OpenAI LLM"]
    G --> H["Structured-output parser"]
    H --> I["JSON recap rendered in browser"]
```

The technical flow worked as follows:

- Speech was transcribed in the browser using the Web Speech API. Audio was not uploaded to n8n for server-side Whisper transcription.
- The frontend packaged each reaction as structured data including an object ID, transcript text, timestamp, visit duration and interface language.
- On finishing the visit, the browser sent the reactions as JSON to an n8n webhook.
- The n8n workflow loaded metadata for the 22 curated objects from Airtable, assembled a grounded prompt and called an OpenAI language model.
- A structured-output parser constrained the response to a predictable JSON format containing elements such as a greeting, visit themes, selected visitor quotes, reflective question and grounded recommendations.
- The JSON response was rendered as the Museum Wrapped experience in the browser.

For rehearsals and offline demonstration, the application also included cached German and English model responses, avoiding dependence on network availability and API credits during the final pitch.

The takeaway flow used an additional privacy-conscious idea: the recap could be compressed into the URL fragment carried by a QR code. Because URL fragments are processed by the browser rather than sent to a web server, the keepsake page did not require a visit database or user account.

## My contribution

My role combined product concept development, interaction design, AI-assisted prototyping, user research and product storytelling.

- Framed the core problem: museums preserve objects and knowledge, but not the visitor's personal experience.
- Defined Memory Lane as an **AI memory companion rather than an AI tour guide**.
- Proposed **Whisper Mode**, turning the constraint of a quiet museum environment into a distinctive interaction concept.
- Translated the concept into a focused feature set: object-linked reflections, favourites, an AI-generated Museum Wrapped and a post-visit takeaway.
- Wrote and iterated a product prompt in **Lovable** to generate the first UI reference, including early capture and Museum Wrapped concepts.
- Reviewed the evolving prototype and identified interaction requirements and issues, including object-level favourites, whisper guidance, language consistency, typography and the ability to finish a visit without leaving a voice note.
- Participated in visitor interviews and translated feedback into design implications, particularly optional voice input, QR-based transfer and reduced emphasis on social sharing.
- Helped maintain a realistic hackathon scope by prioritising a complete core journey over additional modes, continuous recording, location tracking or a free-form chatbot.
- Developed and delivered the narrative structure of the final pitch and led the product storytelling and Q&A.

## Team and implementation

Memory Lane was a collaborative hackathon project. A teammate implemented and deployed the final browser prototype with the assistance of Claude. The n8n workflow, Airtable integration and final frontend code were implemented by other team members.

This repository therefore documents my contribution as a **product and UX case study** rather than duplicating the source code or presenting the implementation as my individual work. The final codebase and its technical documentation are available in the [original implementation repository](https://github.com/neldosik/hacathoon).

## Scope decisions

Several ideas were deliberately excluded from the prototype:

| Not built | Reason |
|---|---|
| Continuous or ambient recording | Inappropriate for privacy and the social setting of a museum |
| Friends and family modes | Added significant interaction complexity within a four-day prototype |
| AI explanation at every object | Would compete with the curator's voice and increase screen time |
| Visitor photographs | The existing museum tablet had no camera and gallery photography raises bystander-privacy concerns |
| Accounts and visit history | Required identity and long-term data storage without supporting the core experience |
| Full indoor positioning | The prototype only needed to communicate the journey convincingly |

This reduction was an important product decision: the team chose to develop the memory loop—capture, connect and return—rather than continuously add features.

## Outcome and reflection

The final presentation combined a three-minute product story with a live prototype demonstration. Mentor feedback highlighted Whisper Mode as a niche idea that gave the project a distinct identity.

The most important lesson was that AI did not need to explain more. Its more meaningful role was to notice connections across small, unstructured fragments and return them to the visitor in a form that still felt like their own experience.

If the project continued, the next priority would be usability and privacy testing with a broader visitor group—especially whether speaking feels natural in real galleries, how much AI interpretation still feels authentic, and whether the resulting recap remains valuable after the initial novelty fades.

## Final pitch

The final presentation focused on the story behind the product: visitors can keep their photographs while losing the thoughts that made the visit meaningful.

[View the final team pitch deck](assets/pitch/memory-lane-pitch-deck.pdf)

I developed and presented the narrative structure of the pitch, while a teammate demonstrated the interactive prototype.

## Credits and content rights

The pitch deck and prototype were created as team deliverables. Museum object images and collection information shown in the prototype originate from the SMÄK online collection and remain subject to their original credits and licence conditions. They are not relicensed through this case-study repository.
