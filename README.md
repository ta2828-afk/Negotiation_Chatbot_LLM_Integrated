# Negotiation Chatbot (Hedging Study)

A scripted negotiation chatbot for a study of hedged versus direct language. The bot is a buyer, Nancy or Nate, who wants a concert ticket; the participant is the seller. An AI model reads each participant message, and every reply the bot sends comes from a fixed script, so conditions differ only in wording.

**Live site:** https://agrawaltoshini-negotiation-chatbot.hf.space

## Conditions

| `condition` | Buyer | Language |
| --- | --- | --- |
| `NancyHedge` | Nancy | Hedged |
| `NancyDirect` | Nancy | Direct |
| `NateHedge` | Nate | Hedged |
| `NateDirect` | Nate | Direct |

Without a `condition`, the bot runs as Nancy, Hedged. Each hedged line matches its direct version except for the hedge words (for example, "possibly" and "maybe").

## How the bot negotiates

- Offers over 8 rounds: $40, $60, $75, $75, $85, $95, $95, $100. A repeated offer is a hold.
- The bot accepts a seller price of $90 or less, or up to $100 once it has made its final offer, after confirming the deal.
- If the seller changes the price during that confirmation and the new price is within the limit, the bot replies "Fine. I accept." and the deal closes.
- If the seller names the same price above $90 three times in a row, the bot warns once and then walks away.
- Messages are written casually: most start in lowercase, some drop apostrophes or dollar signs, and a few contain typos, some followed by a "*correction" message.

## Data sent to Qualtrics

The page sends a `CHATBOT_COMPLETE` message to the parent page and saves these embedded data fields:

| Field | Meaning |
| --- | --- |
| `deal_reached` | 1 if a deal was reached, else 0 |
| `deal_price` | Final price in dollars (0 if no deal) |
| `deal_round` | Round in which the chat ended |
| `condition` | Condition the bot ran |
| `walked_after_stall` | 1 if the bot walked away after the seller held the same price |
| `chat_log` | Full chat as JSON |
| `chat_transcript` | Readable transcript |

## Files

| File | Contents |
| --- | --- |
| `static/index.html` | Chat page, scripted lines and negotiation rules |
| `server.py` | Flask server: serves the page and the `/understand` endpoint that reads messages |
| `requirements.txt` | Python packages |
| `Dockerfile`, `Procfile` | Container and process setup |

## Running locally

```bash
pip install -r requirements.txt
export ANTHROPIC_API_KEY=your_api_key_here
python server.py            # open http://localhost:7860
```

## Deployment

The site runs as a Docker Space on Hugging Face (https://huggingface.co/spaces/agrawaltoshini/Negotiation-Chatbot). A change goes live when the updated file is uploaded to the Space; this repository holds the same code. The API key is a Space secret named `ANTHROPIC_API_KEY` and is never stored in the code.
