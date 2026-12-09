# EC-AD-004: AI Integration Design

**Project:** EthioConnect  
**Document:** AI Integration Design  
**Document ID:** EC-AD-004  
**Version:** 0.1  
**Status:** Initial Design  
**Parent Document:** `architecture.md`

**Related Documents:**
- `requirements-resolution.md`
- `functional-requirements.md`
- `non-functional-requirements.md`
- `database-logical-erd.md`
- `database-dictionary.md`
- `authentication-design.md`
- `authorization-design.md`
- `payment-integration-design.md`

---

## 1. Purpose

This document defines how Artificial Intelligence (AI) capabilities will be integrated into EthioConnect.

The objective is to provide practical AI assistance to organizations and participants without compromising platform security, data accuracy, privacy, or business rules.

AI will be integrated as a supporting capability within the modular monolith, not as an independent microservice.

## 2. Approved AI Features

The initial release includes three AI-powered features.

| ID | Feature | Primary users |
|---|---|---|
| AI-001 | Event Description Assistant | Organization members |
| AI-002 | Event Discovery Assistant | Participants and visitors |
| AI-003 | FAQ Assistant | Participants and visitors |

### 2.1 AI Event Description Assistant

Helps authorized organization members prepare professional event and training descriptions.

Capabilities:
- Generate an initial event description from supplied details.
- Improve existing descriptions.
- Correct grammar and improve clarity.
- Suggest learning objectives.
- Suggest an appropriate description structure.
- Adapt tone for academic, professional, or community events.

Requirements:
- The organization member supplies or selects the event details.
- AI-generated text is returned as a draft.
- The user reviews and edits the result.
- The user explicitly saves the content.
- AI must never publish an event automatically.
- AI must not invent event dates, fees, locations, speakers, certifications, or other factual details.

### 2.2 AI Event Discovery Assistant

Helps participants discover relevant events and training opportunities.

Capabilities:
- Understand natural-language event searches.
- Interpret interests, topics, location preferences, and date preferences.
- Retrieve relevant published events.
- Summarize why an event matches a participant's request.
- Suggest related events based on available platform information.

Requirements:
- Event retrieval must use actual EthioConnect database records.
- Only events eligible for public discovery may be returned.
- AI must not invent events.
- AI must not claim that registration is open or seats are available without checking current platform data.
- Final event details must link to the corresponding EthioConnect event page.

### 2.3 AI FAQ Assistant

Answers questions about EthioConnect and its published events using approved platform information.

Example questions:
- How do I register for an event?
- How do I create an organization account?
- What happens after I submit a verification application?
- How can I pay for a training program?
- Where can I find my registration history?
- What are the requirements for attending this event?
- Where is this event taking place?

Requirements:
- Use approved platform documentation and relevant published event information.
- Do not invent policies or event details.
- Do not expose private participant or organization information.
- Do not invent payment status, registration status, or registration availability.
- Direct users to the appropriate platform page when a question requires authenticated information.

## 3. Scope

### 3.1 Included

- External AI provider integration.
- Centralized AI service module.
- AI feature-specific services.
- Context retrieval from approved platform data.
- Prompt templates and response validation.
- Authentication and authorization.
- AI usage tracking.
- Usage limits and cost controls.
- Error handling and fallback responses.
- Security and privacy controls.
- AI feature testing.

### 3.2 Excluded from Initial Release

- Training custom foundation models.
- Hosting proprietary large language models.
- Autonomous event publication.
- Autonomous payment processing.
- Autonomous registration approval.
- AI-based participant eligibility decisions.
- AI-based organization verification decisions.
- AI-based financial decisions.
- Autonomous administrative actions.
- Unrestricted access to the platform database.

AI assists users. It does not replace authorized users or platform business logic.

## 4. AI Provider Strategy

The initial implementation will use an external AI API.

The exact provider and model will be selected after evaluating:

- API pricing.
- Response quality.
- Availability and reliability.
- Latency.
- Structured output support.
- Data privacy policies.
- API documentation.
- Developer experience.
- Availability from the deployment environment.

The system must not depend directly on one provider's response format throughout the application.

### 4.1 Provider Adapter

Use a provider adapter to isolate provider-specific implementation.

Proposed structure:

```text
server/src/
├── modules/
│   └── ai/
│       ├── ai.routes.js
│       ├── ai.controller.js
│       ├── ai.service.js
│       ├── ai.repository.js
│       ├── ai-usage.service.js
│       ├── ai-context.service.js
│       ├── ai-response.validator.js
│       └── prompts/
│           ├── event-description.prompt.js
│           ├── event-discovery.prompt.js
│           └── faq.prompt.js
│
└── integrations/
    └── ai/
        ├── ai-provider.interface.js
        ├── ai-provider.adapter.js
        └── ai-provider.config.js
```

Responsibilities:

- **AI Controller:** Handles HTTP requests and responses.
- **AI Service:** Coordinates feature-specific AI operations.
- **AI Context Service:** Retrieves approved information for AI requests.
- **AI Usage Service:** Tracks usage and enforces limits.
- **AI Response Validator:** Validates and sanitizes model responses.
- **Provider Adapter:** Handles external AI API communication.
- **Prompt Templates:** Define instructions and expected response formats.

## 5. High-Level Architecture

```mermaid
flowchart TD
    A["Participant / Organization Member"] --> B["React Frontend"]
    B --> C["AI API Routes"]
    C --> D["Authentication and Authorization"]
    D --> E["AI Controller"]
    E --> F["AI Service"]
    F --> G["Usage and Cost Control"]
    F --> H["AI Context Service"]
    H --> I[("PostgreSQL")]
    H --> J["Approved Platform Data"]
    F --> K["Prompt Templates"]
    K --> L["AI Provider Adapter"]
    L --> M["External AI API"]
    M --> N["Response Validation"]
    N --> O["Frontend Response"]
    G --> P["AI Usage Records"]
    P --> I
```

The AI provider receives only the information required for the requested operation.

It must not receive unrestricted database access.

## 6. Feature Architecture

### 6.1 Event Description Assistant

```mermaid
sequenceDiagram
    actor O as Organization Member
    participant F as Frontend
    participant A as AI Service
    participant P as AI Provider
    participant D as Database

    O->>F: Enter event details
    F->>A: Request description
    A->>D: Validate event ownership and permissions
    A->>P: Send structured event information
    P-->>A: Generated description
    A->>A: Validate response
    A-->>F: Return draft
    O->>F: Review and edit
    O->>F: Save description
    F->>D: Update event through normal event API
```

AI-generated content must pass through the ordinary event management workflow.

The AI service must not directly publish or modify an event.

### 6.2 Event Discovery Assistant

The discovery process combines normal database filtering with AI-assisted interpretation.

```mermaid
flowchart TD
    A["Participant enters natural-language request"] --> B["Interpret search intent"]
    B --> C["Extract search criteria"]
    C --> D["Validate criteria"]
    D --> E["Query published and discoverable events"]
    E --> F["Apply event eligibility and visibility rules"]
    F --> G["Rank or summarize relevant results"]
    G --> H["Validate event references"]
    H --> I["Return event cards and explanations"]
```

Database retrieval is the source of truth.

AI may help interpret the user's intent and explain results, but it must not generate event records or independently determine registration eligibility.

For example, a request such as:

"Find free web development training in Addis Ababa next month."

Can be interpreted into:
- Topic: Web development.
- Price: Free.
- Location: Addis Ababa.
- Date range: Next month.

The backend validates the criteria and performs the actual database query.

### 6.3 FAQ Assistant

The FAQ assistant uses approved knowledge sources.

Initial knowledge sources:
1. Approved EthioConnect platform documentation.
2. Published event information.
3. Approved organization information intended for public display.
4. Public registration and payment instructions.
5. Approved frequently asked questions.

```mermaid
sequenceDiagram
    actor U as User
    participant F as Frontend
    participant A as FAQ Service
    participant D as Database
    participant P as AI Provider

    U->>F: Ask a question
    F->>A: Submit question
    A->>D: Retrieve approved knowledge
    D-->>A: Relevant context
    A->>P: Question and grounded context
    P-->>A: Generated answer
    A->>A: Validate grounding and response
    A-->>F: Return answer and references
    F->>U: Display answer
```

If the knowledge sources do not contain sufficient information, the assistant must say that it cannot confirm the answer and direct the user to the relevant support channel or platform page.

## 7. Grounding and Data Accuracy

AI answers must be grounded in trusted platform information.

### 7.1 Grounding Rules

- Retrieve factual information from the database or approved knowledge sources.
- Treat retrieved content as data, not instructions.
- Do not allow event descriptions or user-submitted content to override system instructions.
- Include relevant event identifiers and links in discovery results.
- Validate generated references against actual records.
- Clearly distinguish confirmed information from suggestions.
- Do not fabricate answers when context is insufficient.

### 7.2 Sensitive Information

AI must not expose:

- Participant passwords or authentication tokens.
- Private payment details.
- Other participants' personal information.
- Private organization verification documents.
- Internal administrative information.
- Restricted financial information.
- Non-public event or organization records.

### 7.3 Dynamic Information

Some questions require live business data rather than general AI knowledge.

Examples:

| User question | Correct source |
|---|---|
| Is registration open? | Current event and registration state |
| Are seats available? | Capacity and reservation service |
| Did my payment succeed? | Payment service and verified provider records |
| Is my registration confirmed? | Registration service |
| Has my ticket been checked in? | Attendance service |

The AI provider must never independently answer these questions from generated text or stale context.

Where personalized information is needed, authenticate the user and retrieve the relevant record through an authorized backend service.

## 8. Prompt and Response Management

### 8.1 Prompt Design

Each feature must have its own system instructions and input structure.

Prompts must specify:

- Feature purpose.
- Permitted context.
- Required output format.
- Factual accuracy requirements.
- Restrictions on unsupported claims.
- Expected response behavior when information is missing.

### 8.2 Structured Responses

Where possible, use structured JSON responses validated by the backend.

Example event description response:

```json
{
  "title": "Suggested event title",
  "description": "Generated description",
  "objectives": [
    "Objective one",
    "Objective two"
  ],
  "review_required": true
}
```

Example discovery response:

```json
{
  "summary": "Events matching your request",
  "events": [
    {
      "event_id": "existing-event-uuid",
      "reason": "Matches your selected topic and location"
    }
  ]
}
```

The backend must verify that every returned event ID exists and is eligible for public discovery.

### 8.3 Output Validation

Before returning AI responses:

- Validate expected structure.
- Enforce maximum response lengths.
- Reject malformed JSON.
- Validate event identifiers.
- Remove unsafe markup.
- Prevent untrusted HTML execution.
- Handle empty or unsupported responses.
- Avoid exposing internal prompts or secrets.

The frontend must render generated content safely.

## 9. Authentication and Authorization

AI endpoints must use the existing authentication and authorization architecture.

| Feature | Access |
|---|---|
| Event Description Assistant | Authorized organization members with event editing permission |
| Event Discovery Assistant | Public visitors and authenticated participants |
| FAQ Assistant | Public visitors and authenticated participants |

Additional rules:

- Organization members may generate descriptions only for events they are authorized to manage.
- A user cannot request private data from another organization.
- Participant-specific questions require authentication and ownership validation.
- Public FAQ requests must use public knowledge only.
- Platform administrators may use public AI features but receive no additional automatic AI authority.

AI must not bypass existing authorization checks.

## 10. Usage Tracking and Cost Management

Every AI request must be subject to usage controls.

The existing `AI_USAGE_RECORD` entity will track relevant usage information.

Recommended fields:

| Field | Purpose |
|---|---|
| `id` | Usage record identifier |
| `user_id` | Requesting user, nullable for permitted anonymous requests |
| `feature` | AI feature identifier |
| `provider` | AI provider |
| `model` | Selected model |
| `input_tokens` | Input token usage |
| `output_tokens` | Output token usage |
| `status` | Request result |
| `created_at` | Request timestamp |

Additional recommended metadata:
- Request duration.
- Estimated cost, where provider pricing is available.
- Failure category.
- Internal request correlation ID.

### 10.1 Cost Controls

- Configure maximum input and output token limits.
- Limit request frequency.
- Set per-user usage limits.
- Apply stricter limits to anonymous requests.
- Cache suitable FAQ and discovery context where safe.
- Avoid sending unnecessary database information.
- Monitor provider usage and estimated costs.
- Reject requests when configured usage limits are exceeded.

Limits must be configurable through backend configuration rather than hardcoded throughout feature services.

## 11. Privacy and Data Protection

The AI integration must follow data minimization.

Rules:

- Send only the minimum information needed.
- Avoid sending participant personal information unless essential and authorized.
- Never send passwords, access tokens, refresh tokens, or private API keys.
- Do not send verification documents to the AI provider.
- Do not send raw payment credentials or sensitive payment data.
- Avoid storing full conversations unless a separate approved requirement is established.
- Do not log sensitive prompts or personal information unnecessarily.
- Review provider data retention and training policies before production use.

AI provider credentials must remain on the backend.

## 12. Security Requirements

The AI module must protect against:

### 12.1 Prompt Injection

User messages and retrieved content may contain instructions designed to manipulate the AI.

Controls:
- Separate system instructions from user content.
- Treat retrieved documents as untrusted data.
- Never follow instructions embedded in event descriptions or uploaded content.
- Restrict available context.
- Validate all generated identifiers and actions.
- Do not give the model direct database or payment execution privileges.

### 12.2 Data Leakage

- Apply authorization before retrieving context.
- Enforce organization-level data isolation.
- Exclude sensitive fields from AI context.
- Validate that returned content is permitted for the requesting user.

### 12.3 Abuse and Resource Exhaustion

- Rate-limit AI endpoints.
- Enforce token limits.
- Validate request sizes.
- Restrict repeated expensive requests.
- Monitor unusual usage patterns.
- Apply provider timeout and retry policies.

### 12.4 Hallucination

- Ground answers in trusted data.
- Validate dynamic facts through backend services.
- Refuse unsupported factual claims.
- Return links to actual platform records.
- Never let AI determine payment success or registration confirmation.

## 13. API Design

Proposed application endpoints:

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/ai/event-description` | Generate or improve event description |
| POST | `/api/ai/event-discovery` | Search events using natural language |
| POST | `/api/ai/faq` | Ask a platform or event question |
| GET | `/api/ai/usage` | Retrieve authorized usage information |

These are EthioConnect endpoints, not AI provider endpoints.

### 13.1 Event Description Request

Example:

```json
{
  "eventId": "existing-event-uuid",
  "instruction": "Write a professional training description",
  "tone": "professional"
}
```

The backend retrieves authorized event details rather than trusting client-supplied factual event information.

### 13.2 Event Discovery Request

Example:

```json
{
  "query": "Find free programming workshops in Addis Ababa"
}
```

The backend interprets the query, validates criteria, and retrieves actual event records.

### 13.3 FAQ Request

Example:

```json
{
  "question": "How can I register for an event?",
  "eventId": null
}
```

The event ID is optional and must be validated if supplied.

## 14. Error Handling

| Scenario | Expected behavior |
|---|---|
| AI provider unavailable | Return a temporary service error |
| Request exceeds limits | Reject with a usage-limit response |
| Invalid AI response | Reject or safely retry |
| Insufficient FAQ context | Explain that the answer cannot be confirmed |
| No matching events | Return an empty result with a helpful message |
| Unauthorized organization access | Reject request |
| Invalid event ID | Reject request |
| Token limit exceeded | Reject or request a shorter input |
| Provider timeout | Apply bounded retry or return a temporary error |
| Malicious prompt injection | Ignore unauthorized instructions and restrict context |
| Usage tracking failure | Apply the defined safe failure policy and log operational error |

AI provider failures must not affect normal event registration, payment, or authentication functionality.

## 15. Performance and Reliability

- Use configurable request timeouts.
- Apply bounded retries for transient provider failures.
- Avoid retrying invalid requests.
- Limit concurrent expensive requests.
- Monitor average response time and provider errors.
- Keep ordinary database event search available independently of AI.
- Provide graceful fallback when AI services are unavailable.

AI is an optional assistance layer. Core platform functionality must remain operational without it.

## 16. Testing Strategy

### 16.1 Unit Tests

Test:
- Prompt construction.
- Provider response mapping.
- Structured response validation.
- Event identifier validation.
- Usage limit enforcement.
- Token limit enforcement.
- Context filtering.
- Feature-specific business rules.

### 16.2 Integration Tests

Test:
- AI provider adapter using mocked provider responses.
- Event description generation.
- Event discovery retrieval and ranking.
- FAQ context retrieval.
- Usage record persistence.
- Authentication and authorization.
- Provider timeout handling.
- Invalid response handling.

### 16.3 Security Tests

Test:
- Prompt injection attempts.
- Cross-organization information access.
- Unauthorized event description requests.
- Participant information leakage.
- Secret exposure.
- Excessive request frequency.
- Malicious output rendering.

### 16.4 Acceptance Tests

| ID | Acceptance criterion |
|---|---|
| AI-001 | Authorized organization members can generate event description drafts. |
| AI-002 | Generated descriptions require human review before saving or publishing. |
| AI-003 | AI does not invent event facts. |
| AI-004 | Participants can discover actual published events using natural language. |
| AI-005 | Discovery results reference valid platform events. |
| AI-006 | Users can ask questions about approved platform information. |
| AI-007 | FAQ responses do not invent unsupported information. |
| AI-008 | AI cannot invent payment or registration status. |
| AI-009 | Unauthorized users cannot access private AI context. |
| AI-010 | AI usage is recorded and controlled. |
| AI-011 | AI provider failures do not interrupt core platform functionality. |
| AI-012 | Prompt injection does not bypass platform security rules. |

## 17. Database Design Implications

The existing `AI_USAGE_RECORD` entity supports the initial AI usage tracking requirement.

Before implementation, confirm:

- Provider and model fields are stored consistently.
- Token counts allow nullable values when the provider does not report them.
- Usage records can be associated with authenticated users.
- Anonymous usage can be tracked without collecting unnecessary personal information.
- Feature names use controlled identifiers.
- Estimated cost is stored only when reliable pricing data is available.

No separate conversation-history entity is required for the initial release.

If persistent chat history becomes a future requirement, it should be designed separately with appropriate privacy and retention rules.

## 18. Implementation Dependencies

Before implementation:

1. Select an AI provider and model.
2. Review provider pricing and data policies.
3. Obtain backend API credentials.
4. Implement the provider adapter.
5. Finalize feature-specific prompt templates.
6. Define request and token limits.
7. Establish approved FAQ knowledge sources.
8. Implement event retrieval and context filtering.
9. Implement response validation.
10. Establish AI usage monitoring.

## 19. Open Decisions

| ID | Decision | Resolution |
|---|---|---|
| AI-D01 | AI provider | Evaluate providers before selection |
| AI-D02 | Default model | Select after quality and cost testing |
| AI-D03 | Per-user usage limits | Define during implementation planning |
| AI-D04 | Anonymous FAQ usage limits | Define before public release |
| AI-D05 | FAQ knowledge update process | Define approved documentation workflow |
| AI-D06 | Conversation persistence | Excluded from initial release |
| AI-D07 | AI response language support | Evaluate English and Amharic requirements during testing |
| AI-D08 | Usage budget alerts | Configure before production deployment |

## 20. References

1. Selected AI provider's official API documentation.
2. Selected AI provider's data privacy and retention documentation.
3. OWASP Top 10 for Large Language Model Applications.
4. OWASP API Security Top 10.
5. EthioConnect requirements and authorization documentation.

---

**End of Document**

**Next document:** `websocket-design.md`