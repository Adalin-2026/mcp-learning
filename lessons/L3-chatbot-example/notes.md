# L3

## L3: Chatbot Example

### Goal of this lesson
Get familiar with the chatbot example used in the course: local tools (search arXiv, read saved paper info) plus a chat loop that lets an LLM call them.

### Key ideas (in my own words)
- Idea 1: Tools Are Functions Plus Schemas (`search_papers` and `extract_info`, each described by a JSON `input_schema` the LLM reads)
- Idea 2: The LLM Requests, Your Code Executes (`tool_use` block → `execute_tool` → `tool_result` matched by `tool_use_id`)
- Idea 3: Tool Mapping for Dispatch (a name-to-function dict, so adding a tool doesn't change the loop)
- Idea 4: The Agent Loop (keep calling the model until a response has no `tool_use`, which allows chained calls)
- Idea 5: Tools Share State Through Files (`search_papers` saves JSON per topic in `papers/`, and `extract_info` reads it back)
- Idea 6: Stateless Chatbot (`messages` is rebuilt on every query, so there is no memory across queries)
- Idea 7: Motivation for MCP (the tools are hard-wired into the chatbot; the next lessons move them into an MCP server and add an MCP client)

---

### Notes on this version
- It uses the Anthropic SDK against Moonshot's endpoint (`base_url`) with model `kimi-k2.6`. The key comes from the `MOONSHOT_API_KEY` env var.
- `search_papers` uses the live arXiv API, so it is slower than `extract_info`.
 

### Try it
- Query: `Search for 2 papers on "LLM interpretability"`, then ask about one returned paper ID.
- Exercises: add a third tool, add conversation memory, wrap `execute_tool` in `try/except`.