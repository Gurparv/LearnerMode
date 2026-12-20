### Day 1
What is an AI Agent ?
- Its about finding ways to glue together different calls to LLMs like different messages to chatGPT one after another in order to achieve a goal. In fact, the definition of an AI agent that we're going cover a lot is its about calling an LLM in a loop with tools to achieve a goal.

You can build agents with n8n (without code) demo given by instructor.
But in this course we will make agents with code.

==🟡In short== -> In this course we will build autonomous agents. And after taking this course you can call yourself 'AI Engineer skilled at building Agents'

#### Tools we will need
1. `uv`  python package manager
2. API Keys (Open AI )
3. Github
4. IDE (of your choice)

##### Task 1 -> Create a `.env` file and add your API KEY to it and read it with your python code using `dotenv` library

##### Task 2 -> Your first API call to OpenAI from python code and send a message in the OpenAI familiar format.

#### Task 3 -> Chain LLM calls in python (3-4 question/answer) 

### Exercise
Now try this commercial application:
First ask the LLM to pick a business area that might be worth exploring for an Agentic AI opportunity.
Then ask the LLM to present a pain-point in that industry - something challenging that might be ripe for an Agentic solution.
Finally have 3 third LLM call propose the Agentic AI solution.
We will cover this at up-coming labs, so don't worry if you're unsure.. just give it a try!

#### Task 4 -> Read your resume PDF from python code and a summary text (A brief about you.)

Theory ->
### Sidebar: Three concepts as a refresher
1. System Prompt: the part of the input to the LLM that describes the overall context of the conversation
2. Conversation History: the complete conversation so far
3. The illusion of memory: every message to an LLM is stateless. We pass in the complete conversation so far to give the illusion that it remembers what was said 30 seconds ago...

Github  page -> https://github.com/ed-donner/agents/blob/main/1_foundations/3_lab3.ipynb

#### Task 5 -> Feed your task 4 info about yourself into chat and ask LLM questions about yourself. Make sure it answers your digital twin and dont go outside of this resume context.

#### Task 6 -> Integrate Chat Interface to this app using `gradio or streamlit`

#### Task 7 -> Create a simple tool to equip your LLM eg record-an-email and then create its `json` file to describe this tool to LLM.

#### Task 8 -> Add another LLM as a guardrail which checks output of LLM 1 and decides if it correct and in scope then allow it to go to user. (Use Jev for this or some free LLM like Gemini)



---

### Day 2