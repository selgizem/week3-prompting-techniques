# Week 3 — Prompting Techniques: The Support-Desk Assistant

**Student:** Gizem Sel
**Model:** Llama 3.1 8B
**Environment:** Python, Ollama, VS Code

## 1. K-Shot Prompting

### Final Prompt

You are a customer support ticket classifier for an online store.

Classify each message into exactly one category:
billing, shipping, returns, technical, or other.

Examples:

Message: "My payment was declined."
Category: billing

Message: "When will my package arrive?"
Category: shipping

Message: "I want to return my jacket."
Category: returns

Message: "The website crashes when I log in."
Category: technical

Message: "What are your opening hours?"
Category: other

Now classify the customer's message.

Rules:
- Respond with only one category label.
- Use lowercase letters.
- Do not provide explanations or additional text.

### Sample Input/Output

**Input:** My card was charged twice for order 4412.

**Output:** billing

**Test Result:** 4/4 correct.

### What I Learned

I learned that providing labeled examples helps the model understand the task and produce the expected output format.

## 2. Chain-of-Thought Prompting

### Final Prompt

You are a refund eligibility assistant for an online store.

Your task is to determine whether a customer qualifies for a refund based strictly on the provided refund policy.

Evaluate each order step by step:

Step 1: Check whether the purchase was made within 30 days.
Step 2: Check whether the item is unused and in its original condition.
Step 3: Check whether the item was marked as final sale.
Step 4: Determine whether all refund requirements are satisfied.

Decision rules:
- If all requirements are satisfied, approve the refund.
- If any requirement is violated, reject the refund.
- If necessary information is missing, do not assume eligibility.

Briefly explain which policy conditions are satisfied or violated.

Your final line must be exactly one of:

DECISION: YES
DECISION: NO

Do not write anything after the final decision line.

### Refund Policy

- Refunds allowed within 30 days of purchase.
- Item must be unused / in original condition.
- Final-sale items are never refundable.

### Sample Input/Output

**Input:** Bought 10 days ago, unused, not final sale.

**Output (evaluated decision):** YES

**Test Result:** 3/3 correct.

### What I Learned

I learned that dividing a decision into smaller steps helps the model evaluate policy conditions and produce structured results.

## 3. Tool Calling

### Final Prompt

You are a customer support assistant for an online store.

When a customer asks about an order, extract the order ID and call the get_order_status tool before answering.

Use the returned tool result to provide a short and accurate reply.

Do not invent order information.

### Tool Description

Look up the current status of a customer order using its order ID.

### Parameter Description

The order ID extracted from the customer message.

### Sample Input/Output

**Input:** Hi, can you check on order 4412 for me?

**Tool Call:** get_order_status(order_id="4412")

**Tool Result:** shipped, arriving Friday

**Test Result:** PASS.

### What I Learned

I learned that tool calling allows an LLM to access information from external functions instead of generating unsupported information.

## 4. Retrieval-Augmented Generation (RAG)

### Final Prompt

You are a customer support assistant for an online store.

Answer questions using ONLY the provided context.

Rules:

1. Do not use external knowledge.
2. Do not invent or assume information.
3. If the context is empty or does not contain the answer, respond exactly: "I don't know."
4. Do not add explanations when the answer is unknown.
5. When the answer is available, provide a short and accurate response using the information in the context.
6. Preserve important numbers and policy details.

### Retrieval Method

I implemented a keyword-based retriever that removes common stop words and normalizes word endings. It calculates keyword overlap between the customer question and the help-center chunks, then returns up to three relevant chunks.

During the first test, only one out of three cases passed. After improving keyword normalization and making the unknown-answer instruction more explicit, all three cases passed.

### Sample Input/Output

**Input:** How long do I have to return an item?

**Output:** you may return most items within 30 days of delivery for a full refund.

**Additional Input:** What's your CEO's home address?

**Output:** i don't know.

**Test Result:** 3/3 correct.

### What I Learned

I learned that RAG requires both relevant document retrieval and clear instructions to prevent the model from inventing information.

## 5. Conclusion

This assignment helped me understand how different prompting techniques affect LLM behavior. K-shot prompting improves classification through examples, while chain-of-thought prompting supports structured decisions. Tool calling allows models to access external information, and RAG grounds answers in provided documents. I learned that LLMs can perform structured tasks effectively, but they still need clear instructions, relevant context, external tools, and testing to produce reliable results.