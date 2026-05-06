# AI-Assisted Triage Bot
**An LLM-powered SOC analyst assistant that transforms raw CloudTrail events into structured incident response summaries.**
## Overview
This project integrates Claude 3 Haiku via Amazon Bedrock into a security operations workflow. Raw AWS CloudTrail JSON events are sent to an LLM with a structured system prompt. The model returns a plain-English summary, MITRE ATT&CK mapping, containment recommendation, and confidence rating.
## Architecture
AWS CloudTrail -> S3 Bucket -> SQS Queue -> Lambda -> Amazon Bedrock -> Structured Triage Summary
## Components
| Component | Purpose |
|-----------|---------|
| Amazon SQS | Receives S3 event notifications |
| AWS Lambda | Downloads logs, formats prompt, calls Bedrock |
| Amazon Bedrock | Claude 3 Haiku analyzes events |
| CloudWatch Logs | Captures AI-generated summaries |
## Prompt Engineering
Four design principles: Structured Output, Plain English, Safety Rail (never guess High confidence), Actionable Guidance.
## Sample Output
Event: ListProvisionedModelThroughputs
Summary: An IAM user queried Bedrock model throughputs. Read-only, MFA-authenticated, appears normal.
MITRE ATT&CK: T1526
Containment: Verify authorization with user or manager.
Confidence: Low with explicit reasoning.
## Side-by-Side Comparison
| Criteria | Raw JSON | AI Summary |
|----------|----------|------------|
| Length | 2000+ chars | 300 chars |
| Readable by non-tech | No | Yes |
| Time to understand | 3-5 min | 15 sec |
| MITRE mapped | No | Yes |
| Containment guidance | None | Specific |
## Problems Encountered
1. Anthropic SDK pydantic_core binary incompatible. Fixed: Switched to Bedrock SDK.
2. Bedrock model ID rejected. Fixed: Used Claude 3 Haiku with inference profile.
3. SQS message format mismatch. Fixed: Multi-format parsing.
4. Lambda timeout at 60s. Fixed: Increased to 120s.
## Limitations
Proof-of-concept. LLM summaries are triage accelerators, not replacements for analyst judgment. Model may hallucinate MITRE mappings.
## Skills Demonstrated
AI/ML Integration, Serverless Architecture, Security Automation, AWS Bedrock, Prompt Engineering
## Cost Summary
Lambda: Free Tier | Bedrock: Under $0.01 | SQS: Free Tier | S3: Under $0.01 | Total: Under $0.02
## Screenshot
![AI Triage Summary](triage-summary.png)
