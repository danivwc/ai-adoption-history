# I Built a Manual LLM in 2021. I Just Didn't Know What to Call It.

> Danielle Vantini | DanielleVantini.com | Non-Technical AI Founder

## What I Was Trying to Do

In early 2021, I entered the Global Amazon Alexa Skills Challenge with
an idea: build a voice app that lets women in dangerous situations call
for help without their abuser knowing.

No engineering degree. No coding background. Just a problem I couldn't
let go of, an international team of 300 people, and five weeks.

We won First Place. I was mentored through the process by Curtis Chambers,
former engineering director at Uber, who validated that the prototype was viable.

And looking back at what we actually built — I realize I had hand-constructed
the architecture of what the world now calls a large language model.

## Watch the Demo

[![Glow Up Damas — App Demo](https://img.youtube.com/vi/_NGga-j2AfA/0.jpg)](https://www.youtube.com/watch?v=_NGga-j2AfA)

*The original Glow Up Damas prototype — built in 5 weeks by a non-technical
founder and a team of 300 across 6 countries.*

## What We Actually Built

The skill was called **Glow Up, Damas**. The cover story was free tampons.

A woman registers a secret safe word with her Alexa device. When she's in
danger, she says it. Alexa announces a tampon delivery — cover for the Uber
that's already on the way to take her to a police station or shelter.
No one in the room knows what just happened.

Here's what our Miro board looked like at the time. And here's what I now
know every piece of it actually was:

**We wrote "Utterances" — 15+ variations of the same request.**
"I need a tampon." "Can I get a free tampon?" "I ran out of pads."
We were teaching the system that different words mean the same thing.
That is training data. That is exactly what an LLM learns from millions
of examples — we just did it manually, one phrase at a time.

**We defined "Slots" — variables the system needed to capture.**
The safe word. The delivery address. The time. We called them slots.
Modern AI calls this entity extraction. Same thing.

**We mapped every "Dialog" — every turn of the conversation.**
What the USER says. What ALEXA responds. What happens next.
We were doing context management — tracking where in the conversation
we were and what had already been said. Every AI chatbot does this.
We did it on sticky notes and flowcharts.

**We built the decision tree — the branching logic.**
Emergency or not? Did she say yes or no? Does she need a ride now
or scheduled? We mapped every branch of every possible answer.
I spent weeks on that board. It was huge.

If there had been an LLM in 2021, I could have done the whole
thing in an afternoon. Instead, it took five weeks, three meetings
a week, and a team spread across Nigeria, Brazil, India, Haiti,
Japan, and Mexico.

**We integrated APIs — Uber, Amazon Device Address, crisis hotlines.**
We connected to real systems so the skill could take real action.
That is what "tool use" means in AI today. We were doing it in 2021
with Alexa Skills Kit and AWS Lambda.

## What I Figured Out

I wasn't just building an app. I was building the original version
of what became conversational AI — intent recognition, entity
extraction, context management, output generation, reasoning,
and tool use. All of it. By hand.

The only difference between what we built and a modern LLM is that
an LLM learns the rules automatically from millions of examples.
We wrote every single rule ourselves.

That is not a limitation. That is a credential.

## What This Means for Non-Technical Founders

If you have ever built a chatbot flow, a customer service script,
a decision tree, or a conversation outline — you already understand
how AI works. You just didn't have the vocabulary for it yet.

Most people think AI arrived in 2022 with ChatGPT. But the thinking
behind it — how a machine understands what you mean, remembers what
you said, and decides what to do — that was already happening in
hackathons and competitions years before.

Danielle Vantini did it in 2021. With a Miro board and 300 teammates.

## Next Step

I'm looking at rebuilding Glow Up, Damas with modern AI agents.
What took five weeks and 300 people in 2021 would take days today —
and the app would be smarter, faster, and fully autonomous.

The mission hasn't changed. The tools have.

---

## More From Danielle Vantini
- [DanielleVantini.com](https://daniellevantini.com) — Personal brand hub
- [Instagram: @danivwc](https://instagram.com/danivwc)
- [LinkedIn](https://www.linkedin.com/in/danielle-vantini-w-carboni-5007b556/)
- [2021 Alexa Skills Challenge Win](./20210422_danielle-vantini-wins-2021-global-amazon-alexa-skills-challenge.md)

---

**About Danielle Vantini**
One of the earliest non-technical business adopters of AI — with
documented proof dating to 2018. Danielle Vantini won First Place
at the 2021 Global Amazon Alexa Skills Challenge and has been applying
artificial intelligence to real-world business problems ever since.
Follow her journey at DanielleVantini.com.

[DanielleVantini.com](https://daniellevantini.com) | [Instagram: @danivwc](https://instagram.com/danivwc) | [LinkedIn](https://www.linkedin.com/in/danielle-vantini-w-carboni-5007b556/)

Tags: #AILeadership #WomenInAI #DanielleVantini #NonTechnicalFounder
#AIAdoption #LLM #ConversationalAI #AlexaSkills #ArtificialIntelligence
#PromptEngineering #AIAgents
