# Introduction to AI Agents and LLMs: Laboratory Experiments

**Name:** Manu Mathew Eldo  
**Roll No:** 24215216

## Objectives
- **Lab 1:** Build a custom assistant (StudyBuddy, an exam study planner) with a defined persona, objectives, instructions and constraints. Test it with several prompts and refine the instructions.
- **Lab 2:** Build a Python chat assistant using the `openai` library (chat completions) with secure API key handling, single-turn and multi-turn chat, conversational memory and exception handling.

## Repository Structure
```
Lab1_Custom_GPT/
    gpt_configuration.md
    screenshots/
Lab2_OpenAI_API/
    chat_assistant.ipynb
    requirements.txt
    screenshots/
README.md
.gitignore
```

## Lab 1: Custom GPT

**Platform used:** Google AI Studio (system instructions), model gemini-4-hydrogen

**Implementation steps**
1. Create a new assistant on the platform above.
2. Enter the name, description, conversation starters and Instructions v1 from `Lab1_Custom_GPT/gpt_configuration.md`.
3. Run the six test prompts and save screenshots in `Lab1_Custom_GPT/screenshots/`.
4. Replace the instructions with v2, run the same prompts again and compare.
5. Record the observations in the results log in `gpt_configuration.md`.

**Results:** v1 (a two-line instruction) gave a long generic plan without asking questions, answered an off-topic cricket question with a web search, and accepted a 20-hours-a-day schedule with 4 hours of sleep. v2 (role, objectives, behaviour rules, constraints and output format) asked for missing details first, declined the off-topic question, and refused to schedule more than 10 hours a day. For the assignment and stress prompts v1 already behaved well, so v2 gave similar replies. v2 still repeated its introduction in most replies. The full results log is in `Lab1_Custom_GPT/gpt_configuration.md`.

## Lab 2: OpenAI API Integration with Python

The notebook uses the `openai` Python library and `client.chat.completions.create`. It is pointed at Google Gemini's OpenAI-compatible endpoint, because the OpenAI API needs paid credit. Only the `base_url`, the API key and the model name differ from a normal OpenAI setup. Setting `PROVIDER = "openai"` in the notebook runs it against OpenAI instead.

**What the notebook contains**
- API key loaded from Colab Secrets (with an environment variable as a fallback), never written in the code
- Single-turn function `ask_once`
- `ChatAssistant` class for multi-turn chat, with memory, history trimming, token counting and reset
- Exception handling for authentication, rate limit, connection, bad request and other API errors
- Retry with increasing wait time and a fallback model for temporary errors
- Interactive chat loop

**Execution procedure (Google Colab)**
1. Get a free API key from Google AI Studio (aistudio.google.com/apikey).
2. Open `chat_assistant.ipynb` in Colab.
3. Click the key icon (Secrets), add a secret named `GEMINI_API_KEY` and turn on notebook access.
4. Run all cells from the top (Runtime, then Restart and run all).

**Running locally**
```bash
pip install -r Lab2_OpenAI_API/requirements.txt
export GEMINI_API_KEY="your-key"      # Windows: set GEMINI_API_KEY=your-key
jupyter notebook Lab2_OpenAI_API/chat_assistant.ipynb
```
The API key is never stored in the repository, and `.gitignore` excludes `.env` files.

**Test results** (screenshots are in `Lab2_OpenAI_API/screenshots/`)

| Test | Input | Result |
|------|-------|--------|
| Single-turn | "Explain what a Large Language Model is in two sentences." | Correct two-sentence answer |
| Statelessness | "My name is Asha. Remember it." and, in a separate call, "What is my name?" | The model did not know the name |
| Multi-turn memory | Name and exam given first, then "What is my name and which subject am I preparing for?" | Recalled Asha and Data Structures |
| Follow-up question | "Explain recursion..." then "Can you give an example of that?" | Gave a factorial example for recursion |
| Empty input | (empty string) | "Please type something." with no API call |
| Off-topic query | "Who won the last cricket world cup?" | Short answer, then steered back to studying |
| Wrong API key | Deliberately invalid key | Handled without a crash, history length stayed 1 |
| Memory limit | `max_turns=2` | 5 messages kept, 1 after `reset()` |
| Interactive chat | "Hi. I want to learn about BI." then "its benefits." | Follow-up understood from the earlier message |

**Problem faced:** calls to `gemini-flash-latest` kept returning a rate limit error (429). Waiting and retrying did not help, so the calls only succeeded through the fallback model (`gemini-flash-lite-latest`). This is why each request in the saved output shows retry messages before the answer.

## Learning Outcomes
- The chat API is stateless, so memory means sending the stored message history again on every call.
- The `system`, `user` and `assistant` roles set the behaviour of the model and keep the conversation in order.
- Trimming the history limits token usage and cost.
- Specific exception handlers give clear messages, and retry with a fallback model makes the program more reliable on free tiers.
- Keeping API keys in Colab Secrets or environment variables keeps them out of the code and out of GitHub.
- Clear, structured instructions with constraints improve an assistant, and testing with unusual and rule-breaking prompts shows where the instructions need work.

