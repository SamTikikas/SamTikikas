<a href="https://samtikikas.github.io/"><img src="layers.svg" width="100%" alt="I take hard problems apart. And build systems that stay together. Six layers of a digital product, with one request dropping through each."></a>

I'm **Sam Tikikas**, a full stack AI developer in Hyderabad. I build the whole product: the screen, the AI agents, the backend, and what happens when something breaks.

### [Open the live version →](https://samtikikas.github.io/)

You can push a marble through the system there, then break a server and watch it recover.

---

### A customer paid ₹500. The connection dropped, and no reply came back.

**Did the payment work? Pick what the system should do.**

<details><summary><b>Charge the customer again</b></summary>
<br>

💥 **Charged twice.** The first payment had worked all along. Only the reply got lost.

</details>

<details><summary><b>Assume it failed</b></summary>
<br>

😬 **Paid, but no booking.** They'll call you, and they won't be happy.

</details>

<details><summary><b>Ask again with the same key</b></summary>
<br>

✅ **Charged once, and booked.** The bank has seen that key before, so it returns the first answer.

```js
// Same payment, same key, however many times we ask.
await bank.charge({ amount: 500, key: payment.id })
```

This is the part I enjoy most. [Try the whole failure lab](https://samtikikas.github.io/#reliability).

</details>

---

| Layer | The question I ask |
| :-- | :-- |
| [**Experience**](https://samtikikas.github.io/#experience) | What does the person need to do next? |
| [**Intelligence**](https://samtikikas.github.io/#intelligence) | What can AI decide alone, and what needs a person? |
| [**Orchestration**](https://samtikikas.github.io/#orchestration) | What can run together, and what has to wait? |
| [**Infrastructure**](https://samtikikas.github.io/#infrastructure) | What happens when ten times more people arrive? |
| [**Reliability**](https://samtikikas.github.io/#reliability) | It timed out. Did it really fail? |
| [**Foundation**](https://samtikikas.github.io/#foundation) | What do we know is true? |

**Now:** I help build [Narad](https://narad.synxait.in), an AI hiring platform.

**Have a hard problem?** [Tell me about it](https://samtikikas.github.io/#contact), or find me on [LinkedIn](https://www.linkedin.com/in/samtikikasgera).
