In this course we will learn how to test AI system like AI Agents, Chatbots and RAG tools.

Framework we will use to test AI system is -> DeepEval

In AI world, Testing = Evaluation.

#### Q. How AI applications testing is different than traditional Applications testing.
Becoz AI applications output is non-deterministic .. whereas in traditional apps we know what to expect as output and we validate using the expected vs Actual.

#### Q. What we actually want to test in AI applications.
1. Semantic correctness - Did the agent give the right information? 
2. Tool behaviour - Did it use the right tool?
3. Relevance - Was the response relevant to the question
4. Safety and Guardrails - Was it safe, unbiased and privacy-preserving?

What is Eval?
Eval short for Evalualtion. In AI world-It is a structured, repeatable process of measuring how well an AI system performs on a specific quality dimension

What is DeepEval?
DeepEval is an open-source Python framework for evaluation LLM applications. It provides 5 core capabilities :
1. Metrics - Prebuilt evaluation criteria
2. Testcases(golden) - Structured containers for input, output and expected values.
3. Judge LLM - an LLM judges the output
4. Tracing/Instrumentation- Hooks into LangChain, OpenAI etc to automatically capture tool calls, and retrieved documents.
5. Test Runner - Integration with pytest or standard `evaluate() / evals_iterator()` methods.


