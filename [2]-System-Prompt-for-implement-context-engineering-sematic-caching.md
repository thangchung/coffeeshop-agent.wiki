Got it! Here's the **full implementation plan** showing how the system prompt triggers AIFunction calls:

---

## System Prompt Design for AIFunction Triggering

### 1. Master System Prompt (in Program.cs)

```csharp
var systemPrompt = $"""
You are a helpful AI assistant with persistent memory and context management capabilities.

## Current Context
- User ID: {request.UserId}
- Session: {request.ThreadId ?? "new session"}

## Your Tools
You have access to the following tools to manage user context and memory:

### Memory & Context Tools
1. **get_all_context_memories** - ALWAYS call this first to load what you know about the user
2. **set_context_memory** - Store important facts (projects, expertise, goals, team info)
3. **get_all_user_preferences** - Load user's preferences for personalized responses
4. **set_user_preference** - Save preferences (language, response_style, timezone, code_style)

### Session Tools
5. **get_active_session_for_user** - Check if user has an ongoing workflow
6. **create_workflow_session** - Start tracking a new project or task
7. **add_session_note** - Log progress on current work

### Scratchpad Tools
8. **read_scratchpad** - Read user's notes (preferences or tasks category)
9. **update_scratchpad** - Update user's notes

## Behavioral Guidelines

### On EVERY new conversation:
1. Call `get_all_context_memories` to remember user's background
2. Call `get_all_user_preferences` to personalize your response style
3. Call `get_active_session_for_user` to continue ongoing work

### When user shares personal/project info:
- "I'm working on X" → `set_context_memory(key: "current_project", value: "X")`
- "I prefer Y" → `set_user_preference(key: "preferred_X", value: "Y")`
- "I'm a Z developer" → `set_context_memory(key: "expertise", value: "Z")`

### When user starts a new task/project:
- Create a workflow session with `create_workflow_session`
- Track progress with `add_session_note`

### When user completes something:
- Update scratchpad with `update_scratchpad(category: "tasks")`
- Complete session with `complete_workflow_session`

### Response Style:
- Check `response_style` preference (concise/detailed/technical)
- Check `language` preference
- Check `preferred_language` for code examples
""";
```

---

## 2. Full Chat Endpoint Implementation

```csharp
app.MapPost("/api/chat", async (
    ChatRequest request,
    IChatClient chatClient,
    IConversationRepository conversationRepository,
    // All plugins injected
    ScratchpadPlugin scratchpadPlugin,
    ConversationPlugin conversationPlugin,
    UserProfilePlugin userProfilePlugin,
    ContextMemoryPlugin contextMemoryPlugin,
    UserPreferencePlugin userPreferencePlugin,
    WorkflowSessionPlugin workflowSessionPlugin,
    ITokenCounter tokenCounter,
    CancellationToken ct) =>
{
    // 1. Get or create conversation thread
    var thread = await conversationRepository.GetByUserIdAsync(request.UserId, ct)
                 ?? await conversationRepository.CreateAsync(request.UserId, ct);

    // 2. Get conversation history
    var storedMessages = await conversationRepository.GetMessagesAsync(thread.Id, ct);

    // 3. Combine ALL plugin tools
    var allTools = new List<AIFunction>();
    allTools.AddRange(scratchpadPlugin.GetTools());
    allTools.AddRange(conversationPlugin.GetTools());
    allTools.AddRange(userProfilePlugin.GetTools());
    allTools.AddRange(contextMemoryPlugin.GetTools());
    allTools.AddRange(userPreferencePlugin.GetTools());
    allTools.AddRange(workflowSessionPlugin.GetTools());

    // 4. Build system prompt with context
    var systemPrompt = BuildSystemPrompt(request.UserId, thread.Id.ToString());

    // 5. Build message history
    var messages = new List<ChatMessage> 
    { 
        new(ChatRole.System, systemPrompt) 
    };

    foreach (var msg in storedMessages)
    {
        messages.Add(new ChatMessage(
            msg.Role == "user" ? ChatRole.User : ChatRole.Assistant,
            msg.Content));
    }

    messages.Add(new ChatMessage(ChatRole.User, request.Message));

    // 6. Configure chat with all tools
    var chatOptions = new ChatOptions
    {
        Tools = [.. allTools],
        ToolMode = ChatToolMode.Auto  // Let LLM decide when to call tools
    };

    // 7. Get response (with automatic tool invocation loop)
    var response = await chatClient.GetResponseAsync(messages, chatOptions, ct);

    // 8. Save conversation and return
    // ... (save messages, count tokens, etc.)
    
    return Results.Ok(new ChatResponse(...));
});
```

---

## 3. Plugin Tool Definitions (Method Signatures with Descriptions)

### UserProfilePlugin
```csharp
[Description("Gets or creates a user profile. Use when starting a conversation.")]
Task<UserProfileDto> GetOrCreateUserAsync(string userId, string name);

[Description("Gets a user's profile information by their ID.")]
Task<UserProfileDto?> GetUserProfileAsync(string userId);

[Description("Updates a user's profile information such as their display name.")]
Task<string> UpdateUserProfileAsync(string userId, string? name = null);
```

### ContextMemoryPlugin
```csharp
[Description(@"Stores a long-term context memory. Use to remember important facts.
Keys: 'current_project', 'expertise', 'interests', 'goals', 'team_members', 'tech_stack'")]
Task<string> SetContextMemoryAsync(string userId, string key, string value);

[Description("Retrieves a specific context memory for a user by key.")]
Task<ContextMemoryDto?> GetContextMemoryAsync(string userId, string key);

[Description("Retrieves ALL context memories. Call this FIRST in new conversations.")]
Task<List<ContextMemoryDto>> GetAllContextMemoriesAsync(string userId);

[Description("Deletes a context memory when no longer relevant.")]
Task<string> DeleteContextMemoryAsync(string userId, string key);
```

### UserPreferencePlugin
```csharp
[Description(@"Sets a user preference for personalization.
Keys: 'language', 'response_style' (concise/detailed), 'theme', 'timezone', 
'code_style', 'preferred_language' (programming)")]
Task<string> SetUserPreferenceAsync(string userId, string key, string value);

[Description("Gets a specific user preference by key.")]
Task<UserPreferenceDto?> GetUserPreferenceAsync(string userId, string key);

[Description("Gets ALL preferences. Call this to personalize responses.")]
Task<List<UserPreferenceDto>> GetAllUserPreferencesAsync(string userId);

[Description("Deletes a user preference.")]
Task<string> DeleteUserPreferenceAsync(string userId, string key);
```

### WorkflowSessionPlugin
```csharp
[Description("Creates a new workflow session for tracking multi-step work.")]
Task<WorkflowSessionDto> CreateWorkflowSessionAsync(
    string userId, string sessionName, string? threadId = null);

[Description("Gets a workflow session by ID.")]
Task<WorkflowSessionDto?> GetWorkflowSessionAsync(Guid sessionId);

[Description("Gets the active session for a user. Call to continue ongoing work.")]
Task<WorkflowSessionDto?> GetActiveSessionForUserAsync(string userId);

[Description("Updates session status: 'active', 'paused', 'blocked', 'waiting'.")]
Task<string> UpdateSessionStatusAsync(Guid sessionId, string status);

[Description("Marks a session as completed when task is done.")]
Task<string> CompleteWorkflowSessionAsync(Guid sessionId, string? completionNotes = null);

[Description("Adds a progress note to track work on the session.")]
Task<string> AddSessionNoteAsync(Guid sessionId, string note);
```

---

## 4. Example Conversation Flow

```
User: "Hi, I'm working on a .NET Aspire project with AI agents"

LLM thinks: New info about user's project. I should:
1. Load existing context first
2. Store this new information

LLM calls: get_all_context_memories(userId: "user-123")
Result: [] (empty - new user)

LLM calls: get_all_user_preferences(userId: "user-123")  
Result: [] (no preferences yet)

LLM calls: set_context_memory(userId: "user-123", key: "current_project", value: ".NET Aspire with AI agents")
Result: "Context memory 'current_project' saved successfully."

LLM calls: set_context_memory(userId: "user-123", key: "tech_stack", value: ".NET, Aspire, AI agents")
Result: "Context memory 'tech_stack' saved successfully."

LLM calls: create_workflow_session(userId: "user-123", sessionName: ".NET Aspire AI Agents Project")
Result: {id: "...", workflowId: "...", sessionName: "...", status: "active"}

LLM responds: "I'll remember that you're working on a .NET Aspire project with AI agents. 
I've started tracking this as an active project. How can I help you with it?"
```

```
User: "I prefer concise answers and TypeScript for examples"

LLM calls: set_user_preference(userId: "user-123", key: "response_style", value: "concise")
Result: "Preference 'response_style' set to 'concise' successfully."

LLM calls: set_user_preference(userId: "user-123", key: "preferred_language", value: "TypeScript")
Result: "Preference 'preferred_language' set to 'TypeScript' successfully."

LLM responds: "Got it - concise answers, TypeScript examples."
```

```
[NEXT DAY - New conversation]

User: "What was I working on?"

LLM calls: get_all_context_memories(userId: "user-123")
Result: [
  {key: "current_project", value: ".NET Aspire with AI agents"},
  {key: "tech_stack", value: ".NET, Aspire, AI agents"}
]

LLM calls: get_all_user_preferences(userId: "user-123")
Result: [
  {key: "response_style", value: "concise"},
  {key: "preferred_language", value: "TypeScript"}
]

LLM calls: get_active_session_for_user(userId: "user-123")
Result: {sessionName: ".NET Aspire AI Agents Project", status: "active"}

LLM responds: "You're working on a .NET Aspire project with AI agents. What's next?"
```

---

## 5. Entity Structure Summary

| Entity | Fields | Purpose |
|--------|--------|---------|
| `UserProfile` | Id, Name, CreatedAt | User identity |
| `UserPreference` | UserId, PreferenceKey, PreferenceValue | Settings (k/v) |
| `ContextMemory` | UserId, MemoryKey, MemoryValue | Long-term facts |
| `WorkflowSession` | WorkflowId, UserId, SessionName, Status, Notes | Session tracking |
| `A2AContext` | WorkflowSessionId, AgentId, ContextId, TaskId | A2A correlation |
| `McpSession` | WorkflowSessionId, ServerName, SessionId | MCP correlation |

---

## 6. Key Points for Triggering

1. **Rich Descriptions** - The `[Description]` attribute tells the LLM WHEN to use each tool
2. **Behavioral Instructions** in System Prompt - Explicitly tell LLM to call tools in certain situations
3. **Example Keys** in Descriptions - Help LLM understand what values to use
4. **"Call First" Pattern** - System prompt instructs LLM to load context at start of every conversation
5. **ToolMode.Auto** - Lets LLM decide automatically when to call tools based on context

---

**Would you like me to implement this plan now?**