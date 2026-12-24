<a href="https://samtikikas.github.io/"><img src="layers.svg" width="100%" alt="I take hard problems apart. And build systems that stay together. Six layers of a digital product, with one request dropping through each."></a>

**I'm Sam Tikikas, a full stack AI developer in Hyderabad.** I build whole products: the screens, the AI agents, the backend behind them, and what happens when something breaks.

### [▶ Open my live portfolio](https://samtikikas.github.io/)

Order a pizza and follow it through six layers. Break a server on the way, and watch it recover.

---

## What I've worked on

### [Narad](https://narad.synxait.in), an AI hiring platform

I'm part of the team. I work across its React interface, Node.js backend and AI features, with more than 100 changes merged into the main product.

- **One door for every candidate.** People arrive from forms, spreadsheets and résumé files. Each one becomes a single person, once.
- **Calls that are safe to retry.** Every call request carries its own key, so a retry can't ring the same person twice.
- **An AI brief assistant.** It helps turn a job description into a clear search, and it can't quietly overwrite someone's notes.

### A real-time AI interviewer

A team project. A lead agent hands over to others for technical questions, coding and the final evaluation.

- **Turn-taking on a live call.** It waits through a pause, stops when interrupted, and keeps each answer with the right question.
- **State machines and WebSockets** keep the interview on track and recover the session when a connection drops.
- **OpenTelemetry** records each step, so a problem can be traced.

### A safety system for AI that writes code

My own project, in progress. It sorts each request by risk, works test first, and has a second agent review risky changes. Pushing, merging and deploying stay with a person. It has more than 1,200 tests of its own.

### Medical image segmentation

Student research on finding 10 organs in CT scans, using 4,720 images and comparing UNet, UNETR and DETR. [See the code](https://github.com/SamTikikas/multi-organ-segmentation-transformer-for-CT-medical-Images)

---

## How I think, and what I use

| Layer | The question I ask | Tools I reach for |
| :-- | :-- | :-- |
| [**Experience**](https://samtikikas.github.io/#experience) | What does the person need to do next? | TypeScript, React, Next.js, Redux Toolkit, Tailwind |
| [**Intelligence**](https://samtikikas.github.io/#intelligence) | What can AI decide alone, and what needs a person? | AI agents, LLM evaluation, voice AI |
| [**Orchestration**](https://samtikikas.github.io/#orchestration) | What can run together, and what has to wait? | State machines, WebSockets, webhooks, events |
| [**Infrastructure**](https://samtikikas.github.io/#infrastructure) | What happens when ten times more people arrive? | Python, FastAPI, Node.js, Express, NestJS, Docker |
| [**Reliability**](https://samtikikas.github.io/#reliability) | It timed out. Did it really fail? | OpenTelemetry, Vitest, Playwright, GitHub Actions |
| [**Foundation**](https://samtikikas.github.io/#foundation) | What do we know is true? | MongoDB, Redis, MySQL, Firestore, API contracts |

---

## 🍕 You order a pizza. The app freezes.

Did the order go through? You can't tell, and you're hungry. **What should the app do?**

<details><summary><b>Order again</b></summary>
<br>

🍕🍕 **Two pizzas arrive.** The first order had worked all along. Only the reply got lost.

</details>

<details><summary><b>Assume it failed</b></summary>
<br>

🍳 **You cook dinner.** Then a pizza turns up anyway.

</details>

<details><summary><b>Ask again, with the same order number</b></summary>
<br>

🍕 **One pizza, hot and on time.** The kitchen has seen that number before, so it just says "already cooking".

```js
// Same order, same number, however many times we ask.
await kitchen.order({ pizza: 'margherita', id: order.id })
```

Bookings, messages and phone calls all have this problem. [Break the whole pizza app yourself](https://samtikikas.github.io/#reliability).

</details>

---

## Have a hard problem?

I'm open to freelance work. [Tell me about it](https://samtikikas.github.io/#contact), email [samtikikas@gmail.com](mailto:samtikikas@gmail.com), or find me on [LinkedIn](https://www.linkedin.com/in/samtikikasgera).
