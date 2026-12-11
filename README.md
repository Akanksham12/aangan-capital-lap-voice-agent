# Aangan Capital – Loan Against Property Voice Agent

## Project Overview
This project implements a bilingual AI voice agent for Aangan Capital's Loan Against Property (LAP) customer qualification process using Retell AI.

The agent conducts preliminary qualification conversations with existing customers, explains the LAP offer of up to ₹75 lakh, collects customer and property information, and identifies whether the customer meets the initial eligibility criteria.

## Technology Used

- Retell AI
- AI voice agent with Hindi and English support
- Structured dynamic variable extraction
- Simulation-based testing

## Main Features

- Customer identity verification
- Bilingual Hindi and English conversations
- LAP offer explanation with appropriate approval disclaimers
- Collection of eight qualification details
- Structured extraction of customer responses
- Handling of out-of-order answers
- Eligibility and disqualification logic
- Existing loan transfer and EMI reduction routing
- Final customer confirmation before qualification handoff

## Qualification Details

1. Property type
2. Ownership
3. Original property documents availability
4. Requested loan amount
5. Occupation
6. Income mode
7. Property market value
8. Requested loan tenure

## Testing Summary

Six simulated edge-case scenarios were tested.

- Passed: 5
- Failed: 1
- Pass rate: 83.3%

A separate fully eligible customer simulation was also conducted.

## Known Limitations

- Occasional interruptions during customer responses.
- Cash-income disqualification needs more explicit wording.
- Additional speech timing and turn-taking refinement is required.

## Important Note

This is a simulated assignment prototype. No live customer calls were made. The system has not been represented as production-ready.

## Project Contents

- `prompts/` - Final agent system prompt.
- `configuration/` - Retell configuration documentation and downloaded agent export.
- `qualification/` - Qualification fields and eligibility rules.
- `test-cases/` - Imported simulation test cases.
- `test-results/` - Simulation outcomes and limitations.