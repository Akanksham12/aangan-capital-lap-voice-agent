# Retell Agent Configuration

## Agent Purpose

Bilingual Hindi and English preliminary Loan Against Property qualification assistant for existing Aangan Capital customers.

## Voice and Language

- Primary language: Hindi (India), `hi-IN`
- Response model: Retell LLM
- Voice: `retell-Cimo`
- Voice speed: `1`
- Voice temperature: `1`
- Colloquial model: Disabled
- Expressive mode: Disabled
- Volume: `1`
- Conversation style: Natural, polite, professional, conversational Indian Hindi/English
- Sentence length: Short and easy to understand
- One question at a time
- Respond only after the customer has completed an answer
- Switch between Hindi and English naturally when the customer does

## Speech and Turn-Taking Settings

- Responsiveness: `0.9`
- Interruption sensitivity: `0.35`
- Maximum call duration: 602,000 ms
- DTMF allowed: Yes
- DTMF interruption: Disabled
- Never knowingly interrupt the customer
- Wait through pauses that may occur within a sentence
- Stop speaking immediately if the customer begins speaking
- Do not mistake overlap or an unfinished response for a complete answer
- Clarify unclear amounts, names, property types, and tenure rather than guessing

## Call and Storage Settings

- Channel: Voice
- Timezone: `Asia/Calcutta`
- Data storage: Everything
- Contact memory read: Enabled
- Contact memory update: Disabled
- Signed URL: Disabled
- PII mode: Post-call
- Voicemail action: Hang up
- Start speaker: Agent
- Default customer name: `the customer`

## Opening Message

```text
Hello, this is Aangan Capital's virtual assistant. Am I speaking with {{customer_name}}?
```

## Post-Call Analysis

The exported agent collects:

- `call_outcome`
- `identity_verified`
- `property_type`
- `ownership`
- `original_documents_available`
- `loan_amount_requested`
- `occupation`
- `income_mode`
- `property_market_value`
- `loan_tenure`
- `existing_loan_transfer`
- `callback_datetime`
- `disqualification_reason`
- `qualification_summary`

## Dynamic Variable Extraction Function

```json
{
  "type": "extract_dynamic_variable",
  "name": "extract_lap_qualification_details",
  "description": "Extract and update the customer's Loan Against Property qualification details from the entire conversation so far. Capture any information the customer has already provided, even if it was given out of order or in a previous answer. Never overwrite a clearly captured value with an empty or uncertain value. Distinguish requested loan amount from property market value. If a value is unclear, leave it empty for clarification. Extract only information supported by the conversation.",
  "variables": [
    {
      "type": "string",
      "name": "property_type",
      "description": "Residential, commercial, industrial or agricultural"
    },
    {
      "type": "string",
      "name": "ownership",
      "description": "Sole or joint"
    },
    {
      "type": "string",
      "name": "original_documents_available",
      "description": "Whether original property documents are available"
    },
    {
      "type": "string",
      "name": "loan_amount_requested",
      "description": "Requested loan amount in rupees"
    },
    {
      "type": "string",
      "name": "occupation",
      "description": "Salaried or self-employed"
    },
    {
      "type": "string",
      "name": "income_mode",
      "description": "Bank account or entirely cash"
    },
    {
      "type": "string",
      "name": "property_market_value",
      "description": "Estimated current property market value in rupees"
    },
    {
      "type": "string",
      "name": "loan_tenure",
      "description": "Requested loan tenure in years"
    }
  ],
  "enable_typing_sound": false,
  "speak_after_execution": true,
  "speak_before_execution": false
}
```
