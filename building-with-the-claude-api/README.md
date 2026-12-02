[⬅ Back to course index](../README.md)

# 📚 Building with the Claude API — Course Notes

> Builds on [Claude 101](../claude-101/README.md) and [Claude Code 101](../claude-code-101/README.md).

### 🗺️ Course Map

> 📌 **Partial map:** the sidebar screenshot was cut off after "Response streaming". Units and lessons below the cut are not added yet.

| Unit | Lessons | Status |
|------|---------|:------:|
| 🗂️ **Introduction** | [Ch 1: Welcome to the course](#chapter-1-welcome-to-the-course) | 🔲 |
| 🗂️ **Anthropic overview** | [Ch 2: Overview of Claude models](#chapter-2-overview-of-claude-models) | 🔲 |
| 🗂️ **Accessing Claude with the API** | [Ch 3: Accessing the API](#chapter-3-accessing-the-api) · [Ch 4: Getting an API key](#chapter-4-getting-an-api-key) · [Ch 5: Making a request](#chapter-5-making-a-request) · [Ch 6: Multi-Turn conversations](#chapter-6-multi-turn-conversations) · [Ch 7: Chat exercise](#chapter-7-chat-exercise) · [Ch 8: System prompts](#chapter-8-system-prompts) · [Ch 9: System prompts exercise](#chapter-9-system-prompts-exercise) · [Ch 10: Temperature](#chapter-10-temperature) · Course satisfaction survey *(no notes needed)* · [Ch 11: Response streaming](#chapter-11-response-streaming) · … *(more below the cut)* | 🔲 |

> **Annotation guide for these notes:** 📌 = my own reading from screenshots/context — **not stated in the lesson text itself**. 🔗 = my cross-reference between chapters — **my mapping, not the lesson's wording**. For exam prep, focus on the **📝 Quick Reference** tables and **Key features for exam** bullet lists at the end of each chapter.

---

> 🗂️ **Introduction**

## Chapter 1: Welcome to the course

*(waiting for chapter text)*

---

> 🗂️ **Anthropic overview**

## Chapter 2: Overview of Claude models

> 🎬 Video only (no lesson text). Notes are taken from the two slides shown: "Claude model family" and "Picking the right model".

### 🧠 Key Takeaways

- Claude comes in **three model families: Opus, Sonnet, Haiku**.
- They trade off **intelligence** against **cost/speed**. **Opus** = most intelligent, **Haiku** = cheapest and fastest, **Sonnet** = the balance.
- **Opus and Sonnet support reasoning. Haiku does not.**
- Pick the model by the task: complex or long-running work → Opus, everyday balanced work → Sonnet, high-volume simple work → Haiku.

### 📊 Claude Model Family

![Slide: Claude model family table comparing Opus, Sonnet and Haiku on description, cost, latency, reasoning and best use](assets/L2-models-overview/model-family.png)

| | 🟡 **Claude Opus** | 🟠 **Claude Sonnet** | 🔴 **Claude Haiku** |
|---|---|---|---|
| **Description** | Highest level of intelligence | Intelligent model that balances quality, speed, cost | Most cost-efficient and latency-optimized model |
| **Cost** | High | Medium | Low |
| **Comparative latency** | Moderate | Fast | Fastest |
| **Supports reasoning** | ✅ Yes | ✅ Yes | ❌ No |

### 🎯 Best Used For

| Model | Best used for |
|-------|---------------|
| 🟡 **Opus** | Advanced software development, especially large-scale architecting · Long-running tasks that require sustained focus · Strategic planning with multi-step problem solving · Tasks that could benefit from advanced reasoning |
| 🟠 **Sonnet** | Common coding tasks · Document creation and editing · Content marketing and copywriting · Data analysis and visualization projects · Image analysis · Process automation |
| 🔴 **Haiku** | Quick code completions and suggestions · Content moderation and filtering · Data extraction and categorization · Language translation · Q&A systems and knowledge retrieval · Most high-volume, straightforward text processing tasks |

### ⚖️ Picking the Right Model

![Slide: Picking the right model, Opus, Sonnet and Haiku on an axis from Intelligence to Cost/Speed](assets/L2-models-overview/picking-the-right-model.png)

The slide places the models on one axis: **Intelligence** on the left, **Cost/Speed** on the right.

| Model | Position on the axis | Trade-off |
|-------|----------------------|-----------|
| 🟡 **Opus** | Intelligence end | Highly intelligent, more expensive, higher latency |
| 🟠 **Sonnet** | Middle | Strong balance of intelligence, cost, and speed |
| 🔴 **Haiku** | Cost/Speed end | Moderate intelligence, low cost, highest speed |

### 📝 Quick Reference: Choosing a Claude model (for exam prep)

| Need | Model |
|------|-------|
| Maximum intelligence, complex multi-step problems, long-running focus | **Opus** |
| Balanced quality / speed / cost, general work | **Sonnet** |
| Lowest cost, fastest response, high-volume simple tasks | **Haiku** |
| Reasoning support required | **Opus or Sonnet** (not Haiku) |

### 🎓 Memory tip

**O-S-H = Opus, Sonnet, Haiku**, from most intelligent to most cost/speed-efficient. Cost and latency go **down** as you move from Opus to Haiku. Reasoning is **Yes, Yes, No**.

**Key features for exam:**
- Three families: **Opus, Sonnet, Haiku**.
- **Opus:** highest intelligence, high cost, moderate latency, reasoning ✅.
- **Sonnet:** balanced, medium cost, fast, reasoning ✅.
- **Haiku:** lowest cost, fastest, reasoning ❌.
- Haiku fits high-volume, straightforward tasks (moderation, extraction, translation, Q&A).
- Opus fits large-scale architecting and long-running, multi-step work.

---

> 🗂️ **Accessing Claude with the API**

## Chapter 3: Accessing the API

> 🎬 Lesson covers the complete **request lifecycle**: from a user clicking "send" in a chat interface to Claude's response appearing on screen. Running example in the slides: *"What is quantum computing?"*

![Slide: Chat example, a chat window where the user types "What is quantum computing?"](assets/L3-accessing-the-api/chat-example.png)

### 🧠 Key Takeaways

- Every interaction follows **5 steps:** request to server → request to Anthropic API → model processing → response to server → response to client.
- **Never call the Anthropic API directly from client code.** The request needs a **secret API key** that must not be exposed. Your own **server** holds the key and talks to the API.
- A request can be made with an **official SDK** (Python, TypeScript, JavaScript, Go, Ruby) or a **plain HTTP request**.
- **Four required request fields:** API key, model, messages, max tokens.
- Claude processes the input in **4 stages:** tokenization → embedding → contextualization → generation.
- Generation repeats **token by token** and stops on **max tokens**, **end-of-sequence token**, or a **stop sequence**.
- The response contains **message, usage, stop reason**.
- Don't memorize every detail. The goal is to know the **terminology and the overall flow**.

### 🔁 The Five-Step Request Flow

![Slide: five-step flow from web or mobile app to your server, Anthropic SDK, Anthropic API and back](assets/L3-accessing-the-api/request-flow-overview.png)

| # | Step | What happens |
|---|------|--------------|
| 1 | **Request to server** | The web/mobile app sends the user's text to **your server** |
| 2 | **Request to Anthropic API** | Your server (using the SDK) sends the request to the **Anthropic API** |
| 3 | **Model processing** | Claude tokenizes, embeds, contextualizes and generates |
| 4 | **Response to server** | The API returns the result to your server |
| 5 | **Response to client** | Your server forwards the generated text to the client UI |

### 🔐 Why You Need a Server

![Slide: Request to server. Requests to Anthropic should not be made directly from client code; the secret API key must not be exposed to the client](assets/L3-accessing-the-api/request-to-server.png)

| Rule | Reason |
|------|--------|
| ❌ Don't call the Anthropic API from client code | API requests require a **secret API key** |
| ✅ Client → **your server** → Anthropic API | The key stays stored securely on the server |
| ⚠️ Key exposed in client code | Anyone could extract it and make **unauthorized requests** (serious security vulnerability) |

### 📤 Making API Requests

![Slide: Request to Anthropic API. SDK or plain HTTP; input text goes in a user message inside a list of messages; table of required fields](assets/L3-accessing-the-api/request-fields.png)

- Requests can be made through an **SDK** or with a **plain HTTP request**.
- **Input text** is placed inside a **"user" message**, which is placed in a **list of messages**.
- Official SDKs: **Python, TypeScript, JavaScript, Go, Ruby**.

| Field | Purpose |
|-------|---------|
| **API Key** | Identifies your request to Anthropic |
| **Model** | Name of the model to use (the lesson's example: `"claude-3-sonnet"`) |
| **Messages** | List of messages containing the user's input text |
| **Max Tokens** | Limit on how many tokens the model can generate |

### ⚙️ Inside Claude's Processing (4 Stages)

| # | Stage | What it does |
|---|-------|--------------|
| 1 | **Tokenization** | Breaks the input into small chunks called **tokens** |
| 2 | **Embedding** | Converts each token into an **embedding** (a long list of numbers) |
| 3 | **Contextualization** | Refines each embedding using the **surrounding words** |
| 4 | **Generation** | Computes **probabilities** for the next word and picks one, then repeats |

#### 1️⃣ Tokenization

![Slide: Tokenization splits "What is quantum computing?" into the tokens What, is, quantum, computing, ?](assets/L3-accessing-the-api/tokenization.png)

- Tokens can be **whole words, parts of words, spaces, or symbols**.
- For simplicity, think of **each word as one token**. In the slide, "What is quantum computing?" becomes 5 tokens: `What` · `is` · `quantum` · `computing` · `?`.

#### 2️⃣ Embedding

![Slide: Possible meanings of the word quantum: discrete unit of a physical quantity, quantum mechanics, extremely small, quantum computing](assets/L3-accessing-the-api/embedding-quantum-meanings.png)

- An **embedding** is a long list of numbers that represents **all possible meanings** of a word. Think of it as a **numerical definition** that captures semantic relationships.
- Example: "quantum" can mean a discrete unit of a physical quantity, quantum mechanics/physics, something extremely small (subatomic), or quantum computing.

#### 3️⃣ Contextualization

![Slide: Contextualization, arcs connect each embedding to the others in the sequence](assets/L3-accessing-the-api/contextualization.png)

- Claude **refines each embedding based on the surrounding words** to find the most likely meaning in context.
- The numbers are adjusted to **highlight the appropriate definition**.

#### 4️⃣ Generation

![Slide: Generation, contextualized embeddings go through an output layer that gives a probability for each possible next word](assets/L3-accessing-the-api/generation-output-layer.png)

- The contextualized embeddings pass through an **output layer** that calculates a **probability for each possible next word**.
- Slide example: Quantum 30% · Great 23% · Are 19% · What 10% · This 10% · To 8%.
- Claude does **not always pick the highest-probability word**. It uses a mix of **probability and controlled randomness** to produce natural, varied responses.
- After a word is selected, it is **added to the sequence** and the whole process repeats for the next word.

### 🛑 When Claude Stops Generating

![Slide: after each output token, three checks: max tokens exceeded, stop sequence matched, end of sequence token output](assets/L3-accessing-the-api/generation-stop-conditions.png)

After **each token**, Claude checks:

| Check (slide question) | Meaning |
|------------------------|---------|
| Have we exceeded the **max tokens** provided with the request? | The limit you set was reached |
| Did we generate a token matching a **stop sequence**? | A predefined stop phrase appeared |
| Did we output an **End of Sequence (EOS)** token? | Natural ending |

### 📥 The API Response

![Slide: Response to server. Output text is placed into an assistant message; table of message, usage and stop reason](assets/L3-accessing-the-api/response-data.png)

- The **output text** is placed into an **"assistant" message**.

| Data | Purpose |
|------|---------|
| **Message** | Single message that contains the generated text |
| **Usage** | Number of **input + output tokens** |
| **Stop Reason** | **Why** the model stopped generation |

Your server receives this response and **forwards the generated text** to the client app, where it appears in the UI.

### 💡 Why This Flow Matters

| It helps you… | |
|---------------|--|
| Design **secure architectures** | Protect API keys |
| Set appropriate **token limits** | Match your use case |
| Handle different **stop reasons** | In your application logic |
| **Debug** issues | Know where in the pipeline they might occur |

### 📝 Quick Reference: API request lifecycle (for exam prep)

| Topic | Fact |
|-------|------|
| Flow | Request to server → request to Anthropic API → model processing → response to server → response to client |
| Where the key lives | **Your server**, never client code |
| Required request fields | **API key, model, messages, max tokens** |
| Input format | Text inside a **"user" message** in a **list of messages** |
| Output format | Text in an **"assistant" message** |
| Processing stages | **Tokenization → embedding → contextualization → generation** |
| Stop conditions | **Max tokens · stop sequence · end-of-sequence token** |
| Response data | **Message · usage · stop reason** |
| SDK languages | **Python, TypeScript, JavaScript, Go, Ruby** |

### 🎓 Memory tip

**"T-E-C-G"**: **T**okenize → **E**mbed → **C**ontextualize → **G**enerate. Request needs **K-M-M-M** (**K**ey, **M**odel, **M**essages, **M**ax tokens). Response gives **M-U-S** (**M**essage, **U**sage, **S**top reason).

**Key features for exam:**
- Never expose the API key in client code. Route requests through **your own server**.
- Required fields: **API key, model, messages, max tokens**.
- Input is a **user** message in a list. Output is an **assistant** message.
- 4 processing stages: **tokenization, embedding, contextualization, generation**.
- **Tokens** = words, word parts, spaces or symbols.
- An **embedding** = a list of numbers representing a token's possible meanings. **Contextualization** picks the right one using surrounding words.
- Generation is **probabilistic with controlled randomness**, not always the top word.
- Generation stops on **max tokens, stop sequence, or EOS token**.
- Response = **message + usage (input/output tokens) + stop reason**.

## Chapter 4: Getting an API key

> 📄 Reading page (no video). The next video makes a real request to the Anthropic API, which needs a **secret API key**. This guide shows how to create one in the **Anthropic Console**.

### 🧠 Key Takeaways

- Keys are created in the **Anthropic Console**: `console.anthropic.com`.
- Path: **Get API Key** (dashboard) → **Create Key** → pick **workspace** + **name** → **copy the key**.
- The key is shown **only once**. If you close the window without copying it, **delete the old key and generate a new one**.
- The key **name** is only a label that helps you identify the keys you generate.

### 🪜 Steps to Create an API Key

| # | Step | Details |
|---|------|---------|
| 1 | **Open the Anthropic API Console** | Go to `console.anthropic.com` and log in to your Anthropic account |
| 2 | **Click "Get API Key"** | Button towards the top right of the main dashboard page |
| 3 | **Click "Create Key"** | Button at the top right of the page |
| 4 | **Enter workspace and name** | Workspace: **Default**. Name: any label, the lesson uses **"Anthropic Course"** |
| 5 | **Copy the key** | Shown in a pop-up **once**. Copy it and keep it for the next video |

![Screenshot: Anthropic Console dashboard with Create a prompt, Generate a prompt and Get API Key buttons](assets/L4-getting-an-api-key/console-dashboard.png)

![Screenshot: the Get API Key button highlighted on the dashboard](assets/L4-getting-an-api-key/get-api-key-button.png)

![Screenshot: the Create Key button highlighted on the Create an API key page](assets/L4-getting-an-api-key/create-key-button.png)

![Screenshot: Create API key dialog with workspace Default and key name Anthropic Course](assets/L4-getting-an-api-key/create-key-dialog.png)

### 📝 Quick Reference: Getting an API key (for exam prep)

| Topic | Fact |
|-------|------|
| Where | **Anthropic Console** (`console.anthropic.com`) |
| Button order | **Get API Key** → **Create Key** |
| Create dialog fields | **Workspace** (Default) + **key name** |
| Key name purpose | Helps you **identify** your keys |
| Key visibility | Displayed **once only** |
| Lost the key? | **Delete** the old key and **generate a new one** |

### 🎓 Memory tip

**Get → Create → Name → Copy.** The key is a one-time display: copy it before closing the pop-up. Link back to Chapter 3: this is the secret key that stays on **your server**, never in client code.

**Key features for exam:**
- Keys come from the **Anthropic Console**.
- The key is shown **once**. A lost key cannot be viewed again, so **delete and regenerate**.
- Creating a key needs a **workspace** (Default) and a **name** (an identification label).
- The key is **secret**: keep it on the server (see Chapter 3).

## Chapter 5: Making a request

> 📄 Reading page. Makes the first request to the Anthropic API using **Python** in a **Jupyter notebook**.

### 🧠 Key Takeaways

- Install **`anthropic`** (the SDK) and **`python-dotenv`** (loads the `.env` file).
- Store the key in a **`.env`** file as `ANTHROPIC_API_KEY`. This keeps it out of your code and out of version control. **Always add `.env` to `.gitignore`.**
- Create a client with `Anthropic()`. 📌 The key is not passed in the code shown, so the SDK presumably reads it from the environment variable set by `load_dotenv()` (my reading, not stated in the lesson).
- Send a request with **`client.messages.create()`**. It needs **three parameters: `model`, `max_tokens`, `messages`**.
- **`max_tokens` is a safety limit, not a target.** Claude writes what it thinks is appropriate and only stops early if it hits the cap.
- **Messages** have a **`role`** (`"user"` or `"assistant"`) and **`content`** (the text).
- Read the generated text with **`message.content[0].text`**.

### 🛠️ Setting Up Your Environment

| Step | Code / action | Why |
|------|---------------|-----|
| 1. Install packages | `%pip install anthropic python-dotenv` | SDK + `.env` loader |
| 2. Create `.env` file (same directory as the notebook) | `ANTHROPIC_API_KEY="your-api-key-here"` | Keeps the key out of code and version control |
| 3. Ignore `.env` in git | Add `.env` to `.gitignore` | Prevents accidentally committing the key |
| 4. Load variables | `from dotenv import load_dotenv` · `load_dotenv()` | Makes the key available to the SDK |
| 5. Create client + model | `from anthropic import Anthropic` · `client = Anthropic()` · `model = "claude-sonnet-4-0"` | Client for requests, model name to use |

> 💡 The lesson's example model name is **`"claude-sonnet-4-0"`**.

### ⚙️ The `create` Function

![Slide: The create function, with model, max_tokens and messages explained](assets/L5-making-a-request/create-function.png)

`client.messages.create()` **generates text by making a request to Claude.**

| Parameter | Slide explanation | Notes |
|-----------|-------------------|-------|
| `model` | Name of the model to use for generating text | e.g. `"claude-sonnet-4-0"` |
| `max_tokens` | Caps the length of the response (slide example: **1000 tokens**) | **Safety limit, not a target.** If set to 1000, Claude stops after 1000 tokens even if it has more to say |
| `messages` | Input to the model (list of messages to send) | The conversation history you send to Claude |

### 💬 Understanding Messages

![Slide: user message is content we want to feed into the model; assistant message is content the model has produced](assets/L5-making-a-request/messages-user-assistant.png)

Messages represent the conversation, similar to a chat application.

| Message type | `role` | Meaning |
|--------------|--------|---------|
| **User message** | `"user"` | Content **we want to feed into the model** (written by humans) |
| **Assistant message** | `"assistant"` | Content **the model has produced** (responses Claude generated) |

Each message is a **dictionary** with:
- **`role`**: `"user"` or `"assistant"`
- **`content`**: the actual text

### 🚀 Making Your First Request

```python
message = client.messages.create(
    model=model,
    max_tokens=1000,
    messages=[
        {
            "role": "user",
            "content": "What is quantum computing? Answer in one sentence"
        }
    ]
)
```

Claude processes the request and returns a **response object** with the generated text plus **metadata** about the request.

### 📤 Extracting the Response

```python
message.content[0].text
```

- The response object holds a lot of information. Usually you only want the **generated text**, which is at **`message.content[0].text`**.
- Example output: *"Quantum computing is a type of computation that leverages quantum mechanics principles like superposition and entanglement to process information using quantum bits (qubits)…"*

### 📝 Quick Reference: Making a request (for exam prep)

| Topic | Fact |
|-------|------|
| Packages | `anthropic`, `python-dotenv` |
| Key storage | `.env` file with `ANTHROPIC_API_KEY`, listed in `.gitignore` |
| Load env vars | `load_dotenv()` |
| Client | `client = Anthropic()` |
| Request function | `client.messages.create()` |
| Required parameters | **`model`, `max_tokens`, `messages`** |
| `max_tokens` | **Safety limit**, not a target length |
| Roles | **`"user"`** (human input) · **`"assistant"`** (Claude's output) |
| Message shape | Dict with **`role`** and **`content`** |
| Get the text | **`message.content[0].text`** |

### 🎓 Memory tip

**Three to create: M-M-M** (**M**odel, **M**ax tokens, **M**essages). Key goes in **`.env`**, and `.env` goes in **`.gitignore`**. Text comes out of **`.content[0].text`**.

🔗 Compare with Chapter 3: the request there listed **API key, model, messages, max tokens**. 📌 In this chapter's code the API key is not an argument of `create()`; it is set up through `.env` and the client.

**Key features for exam:**
- Install `anthropic` + `python-dotenv`. Keep the key in `.env`, add `.env` to `.gitignore`.
- `client.messages.create()` takes **`model`, `max_tokens`, `messages`**.
- `max_tokens` is a **cap**, not a goal. Claude stops early on its own.
- Two roles: **`user`** and **`assistant`**. Each message = `{"role": …, "content": …}`.
- The response text is at **`message.content[0].text`**.

## Chapter 6: Multi-Turn conversations

*(waiting for chapter text)*

## Chapter 7: Chat exercise

*(waiting for chapter text)*

## Chapter 8: System prompts

*(waiting for chapter text)*

## Chapter 9: System prompts exercise

*(waiting for chapter text)*

## Chapter 10: Temperature

*(waiting for chapter text)*

## Chapter 11: Response streaming

*(waiting for chapter text)*
