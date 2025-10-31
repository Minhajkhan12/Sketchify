# Sketchify
**Product Requirements Document for the AI Text‑to‑Sketch Educator
Vision and Mission
**
**Vision:** Democratise complex AI knowledge by turning any natural‑language question into a simple, hand‑drawn diagram and succinct explanation. When a mid‑level AI practitioner or a curious student asks, “What is Atlas?” or “How does Codex compare to other tools?”, the application should immediately sketch the answer and show where it sits within the larger ecosystem.

**Mission:** Build a trusted educational companion that combines up‑to‑date AI research, intuitive visualisations and concise summaries. The tool empowers users to learn by seeing – leveraging evidence that visuals significantly improve memory retention
support.gorilla.sc
 and comprehension
support.gorilla.sc
 – while staying grounded in real‑world comparisons and familiar contexts.

Target Audience and Positioning

Primary audience: people who understand basic AI concepts but want to deepen their knowledge. This includes mid‑career software engineers, product managers exploring AI integration, and advanced students. They need reliable, succinct answers with visual aids, not just raw text.

Secondary audience: newcomers to AI who find technical articles intimidating. By breaking concepts into diagrams and highlighting relationships, the app lowers the barrier to entry.

Our product differentiates itself from traditional Q&A or search tools by offering concept sketches rather than dense paragraphs. Competing services like ChatGPT Atlas provide page summaries, search and agentic tasks
help.openai.com
 but do not visualise relationships or compare products visually.

**High‑Level Overview**

The app listens for a user’s question or pasted news article, classifies the topic, fetches authoritative descriptions (from documentation, blogs or release notes) and generates two outputs:

Diagram: A hand‑drawn‑style sketch showing the component’s place in the ecosystem. Example: asking “What is Atlas?” draws a hierarchy of OpenAI → ChatGPT → Atlas and compares it with Google → Chrome. The diagram highlights that Atlas is an AI browsing tool inside OpenAI’s product stack and contrasts it with Chrome’s generic browsing role.

Gist: A short, neutral description summarising what the product does, why it matters and how it compares to existing tools. If the query concerns Codex, the gist would summarise its agentic coding capabilities (dynamic thinking time
skywork.ai
, task autonomy
skywork.ai
, specialised code review
skywork.ai
 and multi‑modal inputs
skywork.ai
) and mention that older models lacked these features.

The combination of visual and textual outputs ensures both quick comprehension and deeper context.

**Functional Requirements**
1. Text Ingestion and Classification

Natural language input: Accept questions or passages of text. Detect whether the input refers to an AI model, tool, research paper, company or general concept.

Source retrieval: Pull up‑to‑date descriptions from trusted sources (official docs, release notes, reputable blogs). For ChatGPT Atlas, for example, the system should reference features like smarter search, page summaries, inline writing help and agent mode
help.openai.com
. For Cursor, it should capture the latest innovations: integration of GPT‑5, Claude Sonnet 4.5, Gemini 2.5 Pro and Grok; background agents; improved Tab model
grow-fast.co.uk
.

**2. Diagram Generation**

Ecosystem placement: Determine the parent company or framework and create hierarchical nodes. For Atlas, draw OpenAI → ChatGPT → Atlas; for Codex (GPT‑5 Codex), draw OpenAI → ChatGPT → Codex → GPT‑5 Codex, and note that the model introduces dynamic thinking time and agentic coding
skywork.ai
.

Comparison node: Identify a relevant mainstream analogue and add a branch. Atlas should be compared to Google Chrome because both are browsers. Codex could be compared to GitHub Copilot or Cursor (another AI coding assistant) since those are widely adopted.

Icons and logos: Show logos of mainstream comparators for familiarity. When comparing Atlas to Chrome, include the Chrome logo:

**3. Gist and Explanation
**
Concise summary: Produce a two–five sentence description covering what the product does, its key features and why it matters. Summaries should be precise and avoid marketing fluff. For Atlas, note features such as smarter search, on‑page summarisation, inline writing help, browser memories and agentic tasks
help.openai.com
. For Codex, call out the ability to run for hours on complex tasks
skywork.ai
, perform code review and refactoring
skywork.ai
 and work with images or diagrams
skywork.ai
.

Ecosystem context: Explain where the product sits relative to its creator and competitor. Example: “Atlas is an AI‑enhanced web browser built on ChatGPT, part of OpenAI’s product suite. It contrasts with Google Chrome’s generic browser with Gemini integration.”

Comparative insight: Summarise at least two similarities and two differences between the product and its comparator (e.g., both Atlas and Chrome enable web browsing, but only Atlas offers page summarisation, real‑time AI queries and agent mode). For Codex vs Cursor, highlight that both support multi‑file edits and agentic coding, but Codex’s GPT‑5 version introduces dynamic thinking time
skywork.ai
 and sandboxed execution
skywork.ai
, whereas Cursor emphasises background agents and pricing flexibility
grow-fast.co.uk
.

**4. Educational Modes**

Layered detail: Offer simplified diagrams for beginners (just a few boxes and arrows) and more detailed layers for experienced users (show submodules like library search, GPTs marketplace, memory management
help.openai.com
, etc.).

Highlight categories: Use coloured highlighter strokes to label different areas (e.g., system architecture, networking, security, robotics). This helps users quickly identify which domain the product touches.

Updates feed: Provide a panel where users can paste the latest news (e.g., Gemini Robotics 1.5 release). The system should parse the article, extract the key innovations (such as the VLA model that turns instructions into motor commands and thinks before acting
deepmind.google
deepmind.google
), and generate a sketch that shows how the model interacts with the ER 1.5 planner
deepmind.google
.

**5. Usability and Accessibility**

Cross‑platform: Deliver as a web app with a responsive canvas and as extensions for ChatGPT Atlas and Google Chrome. Users should be able to send highlighted text directly to the app.

Accessibility: Support keyboard navigation and screen readers. Use high‑contrast colours for highlighter strokes and adjustable font sizes.

Performance: Render diagrams quickly and allow users to refine them with natural‑language commands (e.g., “Add Codex and compare to Copilot”).

Non‑Functional Requirements

Accuracy: The AI must reliably categorise products and retrieve up‑to‑date information. Provide citations to sources (footnote numbers linking to documentation or blog posts).

Privacy: Follow ChatGPT Atlas’s privacy controls – let users decide whether diagrams and queries are stored
help.openai.com
.

Scalability: Use a microservices architecture with separate services for NLP parsing, knowledge retrieval, graph layout and rendering, enabling horizontal scaling as user base grows.

Example User Stories

Mid‑career engineer asks: “What is Atlas?”

The app responds with a diagram showing OpenAI → ChatGPT → Atlas and a branch to Google → Chrome, including the Chrome logo. It highlights Atlas’s unique features: smarter search, page summarisation and agent mode
help.openai.com
. A short description contrasts Atlas with Chrome, explaining that Chrome is a general browser with Gemini extensions while Atlas integrates AI at its core
skywork.ai
.

Student pastes a blog about GPT‑5 Codex.

The app extracts improvements (dynamic thinking time
skywork.ai
, agentic task autonomy
skywork.ai
, code review and refactoring
skywork.ai
, multi‑modal inputs
skywork.ai
) and generates a hierarchy: OpenAI → ChatGPT → Codex → GPT‑5 Codex. It compares with Cursor and Copilot, noting that Cursor features background agents and a rebuilt Tab model
grow-fast.co.uk
.

Researcher checks news on Gemini Robotics 1.5.

The app sketches two cooperating models: the ER 1.5 model planning and calling tools, and the Robotics 1.5 model converting instructions into motor commands
deepmind.google
. The gist explains that the system allows robots to think before acting and learn across different embodiments
deepmind.google
deepmind.google
.

Success Metrics

Time to clarity: average seconds from user question to diagram + summary. Target < 5 seconds.

Comprehension rate: percentage of users reporting that the diagram and gist improved their understanding (surveyed after session). Target > 90 %.

Update coverage: number of new AI releases (models, tools) incorporated into the knowledge base within one week of public announcement. Target: all major AI releases.

Feature accuracy: percentage of diagrams correctly categorising products (e.g., placing Atlas under OpenAI). Target > 98 %.

Conclusion

This product aims to be the go‑to educational tool for the rapidly evolving AI space. By combining real‑time information retrieval, diagram generation and concise explanations, it will give mid‑level practitioners and aspiring learners a clear mental model of where new tools fit, how they compare to existing technologies and why they matter. The inclusion of familiar logos and mainstream comparisons (e.g., Chrome) ensures the sketches are relatable, while layered detail caters to both novices and experts. Grounded in research on the superior learning power of visual aids
support.gorilla.sc
support.gorilla.sc
 and the latest capabilities of platforms like ChatGPT Atlas
help.openai.com
 and Cursor
grow-fast.co.uk
, this PRD provides a solid foundation for building an innovative AI‑driven educational app.
