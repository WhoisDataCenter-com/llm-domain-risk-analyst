# LLM Domain Risk Analyst

Turns a domain's WHOIS record into a short risk summary using an LLM of your choice (any OpenAI-compatible endpoint).

**The output is a suggestion, not proof.** Verify before blocking or accusing anyone.

## Requirements
Python 3.8+ (standard library only) and a paid API key: https://app.whoisdatacenter.com/sign-up

## Run
```bash
export WDC_API_KEY=YOUR_API_KEY
export LLM_URL=http://localhost:11434/v1/chat/completions
export LLM_MODEL=your-model-name
# export LLM_API_KEY=...   (hosted LLMs only)
python3 risk_analyst.py example.com
```

## Privacy
Contact fields (names, emails, phones, addresses) are removed before the record is sent to the LLM.

## API used
`GET https://api.whoisdatacenter.com/v4/domain` (uses API credits). WHOIS records older than 5 years are not served.
