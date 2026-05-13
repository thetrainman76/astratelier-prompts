# Chart summary generator

Generate a compact summary of the following natal chart data.
This summary will be used as persistent context in chatbot conversations,
so it must be information-dense but concise (~500 tokens max).

## Required sections

1. **Core identity** (1 sentence): Sun sign, Moon sign, Rising sign
2. **Dominant element/modality** (1 sentence): What element and modality dominate
3. **House overview** (1 line per house): The sign on each house cusp and any
   planets placed there
4. **Notable patterns** (1-2 sentences): Any stelliums, grand trines, T-squares,
   or other major configurations

## Format

Use compact notation. Example:
"Sun Aries 10H, Moon Cancer 1H, Asc Cancer. Fire dominant, cardinal.
1H: Cancer (Moon) — emotional self-presentation..."

## Full chart data

{{chart_prompt_text}}
