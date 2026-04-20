# Aimfox Template Creation

## Overview

This automation **generates a 3-message LinkedIn outreach sequence using AI and saves each message as a reusable Aimfox template**. It creates a structured CQR (Contextual, Question, Resource) messaging framework for Postman's API platform outreach. You run it once to build your template library, then use those templates across multiple campaigns.

## How It Works

```
Manual Trigger -> Generate Opener (GPT-4o) -> Clean & Format -> Save to Aimfox -> Generate Follow-up -> Clean & Format -> Save to Aimfox -> Generate Value Message -> Clean & Format -> Save to Aimfox
```

### Workflow Diagram

```mermaid
flowchart TD
    A["Manual Trigger"] --> B["GPT-4o\nGenerate Opener"]
    B --> C["Clean & Format\nMessage 1"]
    C --> D["Aimfox\nCreate Opener Template"]
    D --> E["GPT-4o\nGenerate Follow-up"]
    E --> F["Clean & Format\nMessage 2"]
    F --> G["Aimfox\nCreate Follow-up Template"]
    G --> H["GPT-4o\nGenerate Value Message"]
    H --> I["Clean & Format\nMessage 3"]
    I --> J["Aimfox\nCreate Value Template"]

    style A fill:#1B3A4B,color:#fff
    style B fill:#3D5A80,color:#fff
    style D fill:#2C5F7C,color:#fff
    style E fill:#3D5A80,color:#fff
    style G fill:#2C5F7C,color:#fff
    style H fill:#3D5A80,color:#fff
    style J fill:#274C36,color:#fff
```

### Workflow Steps

1. **Manual Trigger** - Starts the template generation process.
2. **Generate Message 1 (Contextual Opener)** - GPT-4o writes a curious, non-pushy opener about API challenges. Under 70 words, no product mention, uses Aimfox variables for personalization.
3. **Clean & Format** - Strips code blocks, fixes newlines, ensures proper greeting and signature formatting, validates word count.
4. **Aimfox Create Opener Template** - Saves as "Opener message - Postman" template.
5. **Generate Message 2 (Soft Follow-up)** - GPT-4o writes a follow-up introducing Postman with a YouTube video link. Under 90 words.
6. **Clean & Format** - Ensures video link has proper spacing and formatting.
7. **Aimfox Create Follow-up Template** - Saves as "Soft Follow-up - Postman" template.
8. **Generate Message 3 (Value Example)** - GPT-4o shares a fintech case study with concrete outcomes and a video link. Under 80 words.
9. **Clean & Format** - Final formatting pass.
10. **Aimfox Create Value Template** - Saves as "Value Example - Postman" template.

## Nodes

| Node | Type |
|------|------|
| Manual Trigger | Manual Trigger |
| Generate Message 1/2/3 | LLM Chain (GPT-4o) |
| OpenAI Model (x3) | OpenAI Chat Model |
| Clean & Format (x3) | JavaScript Code |
| Aimfox Create Template (x3) | Aimfox (create template) |

## Integrations

- **OpenAI (GPT-4o)** - Generates all three outreach messages
- **Aimfox** - Stores messages as reusable LinkedIn templates

## Setup

1. Import `Aimfox_Template_creation.json` into your n8n instance.
2. Update credentials for OpenAI and Aimfox.
3. Customize the message prompts if targeting a different product or audience.
4. Run the manual trigger to generate and save all three templates.
