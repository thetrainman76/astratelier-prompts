# Astratelier Prompts

Version-controlled prompt templates for the Astratelier astrology platform.

## Structure
- `prompts/` — prompt templates organised by reading type
- `samples/` — output samples for quality review
- `changelog.md` — history of changes with rationale

## How prompts work
Each prompt directory contains:
- `system.md` — the system prompt (personality, constraints, methodology)
- `user-template.md` — the user prompt with {{variable}} placeholders
- `config.yaml` — model, temperature, max_tokens, caching settings

## Variables available in templates
- {{planets}} — formatted planet positions
- {{houses}} — house cusp positions
- {{aspects}} — calculated aspects with orb values
- {{chart_prompt_text}} — pre-serialised full chart data
- {{chart_summary}} — compact chart summary (chatbot only)
- {{chart_excerpt}} — topic-specific chart section (chatbot only)
- {{conversation_summary}} — compressed older messages (chatbot only)
- {{recent_messages}} — last 6 messages in full (chatbot only)
- {{tone_style}} — reading tone preference
- {{reading_type}} — full or teaser
- {{user_tier}} — free or paid

## Review workflow
1. Create a branch and modify prompts
2. Generate a sample reading using the test fixture
3. Save sample to samples/ with date
4. Add review notes describing what to improve
5. Iterate or merge

## Key principle
The AI is an editorial synthesiser, not an astrologer. The interpretive
methodology is encoded in the aspect engine. The prompts instruct the AI on
how to articulate that pre-computed analysis — never to invent its own.
