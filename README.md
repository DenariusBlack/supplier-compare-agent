# Supplier Compare Agent

Enter 2-3 suppliers and get an AI-powered comparison with risk analysis and recommendation.

## How It Works

1. Enter supplier names and details
2. Claude AI analyzes each supplier across key dimensions
3. Get a structured comparison table with winner recommendation

## Tech Stack

- Claude API (Anthropic)
- Node.js
- HTML/CSS

## How to Run

```bash
ANTHROPIC_API_KEY=your_key node server.js
```

Open http://localhost:3001 in your browser.

## Example Output

Compares suppliers across risk score, strengths, and weaknesses — then recommends the best choice with reasoning.

## Weighted Scoring Matrix

Each supplier is evaluated across 5 dimensions with assigned weights:

| Dimension | Weight | Notes |
|-----------|--------|-------|
| Price competitiveness | 25% | Unit cost vs market baseline |
| Verified track record | 25% | Reviews, history, references |
| Lead time | 20% | Days from order to ship |
| MOQ flexibility | 15% | Minimum order quantity fit |
| Communication quality | 15% | Response speed and clarity |

Scores are calculated deterministically per dimension, then weighted and summed before Claude synthesizes the final recommendation. The AI does not assign scores — it interprets them.

## Structured Output (JSON example)

```json
{
  "winner": "Supplier B",
  "scores": {
    "Supplier A": 61,
    "Supplier B": 78,
    "Supplier C": 54
  },
  "comparison": {
    "Supplier A": { "strengths": "Low price", "weaknesses": "Slow lead time, no reviews" },
    "Supplier B": { "strengths": "Verified history, fast shipping", "weaknesses": "Higher MOQ" },
    "Supplier C": { "strengths": "Flexible MOQ", "weaknesses": "Poor communication, high price" }
  },
  "recommendation": "Supplier B offers the best balance of verified reliability and lead time for this order profile."
}
```

## Architecture

```
User Input (2-3 supplier names + details)
        ↓
Weighted Scoring Engine (5 dimensions, deterministic)
        ↓
Claude API Call (scored context + comparison prompt)
        ↓
JSON Response: winner, scores, strengths/weaknesses, recommendation
        ↓
Frontend: comparison table + winner highlight
```
