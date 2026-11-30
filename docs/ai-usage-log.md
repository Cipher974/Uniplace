# AI usage log

One entry per meaningful use.

| Date | Member | Tool and model | Purpose | Prompt summary | Kept | Modified (how) | Rejected (why) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 27/11 | Abdulrahman | Claude (claude-sonnet-5-5) | Understand the system | Describe the student, recruiter and coordinator workflows from the code | The information | Changed statements based on my understanding | Not rejected |
| 28/11 | Abdulrahman | Claude (claude-sonnet-5-5) | Plan the testing | Explain black-box and white-box testing for Q2 and suggest risks | All | Not modified | Not rejected |
| 28/11 | Abdulrahman | Claude (claude-sonnet-5-5) | API probing | Give sample Engine requests and responses (Claude ran them with curl and pointed out three mismatches with the contract) | Different UI | Used postman to test the API instead of curl | Not rejected |
| 28/11 | Abdulrahman | Claude (claude-sonnet-5-5) | Draft test strategy | Draft the test strategy | All | Not modified | Not rejected |
| 29/11 | Abdulrahman | Claude (claude-sonnet-5-5) | Test design | Generate test cases for APP, OFF and INT | All | Not modified | Not rejected |
|30/11| Abdulrahman | Claude (claude-sonnet-5-5) | Summarization | Read word document, and summarize | Altered statements | Changed a couple of words to match the document's structure | Not rejected

## Reflection

Where AI helped: Understanding the system, writing test cases, testing the system.

Where AI was wrong or incomplete: Because I had to switch agents between Claude and Gemini, Gemini is incapable of reading GitHub URLs, and claude has limited tokens.
Gemini did not have the context claude had, so it would occassionally get summarizations or tests wrongfully.
Gemini would also tell me some test cases fail when they actually pass.

How I checked it: I checked each step of the test cases, and I manually attempted to replicate them.
