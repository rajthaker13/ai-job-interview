# CodeRoyale

CodeRoyale’s web interview coach pairs coding problems with a job description. Candidates write code, explain their reasoning in chat and review feedback on both their solution and their explanation.

![Sample coach report with technical and verbal scores, written feedback and related practice problems](docs/interview-report.jpg)

*Local render of the report screen. The scores, comments and problem list come from a fictional practice session.*

## A practice session

- [Profile](src/screens/Profile/index.js) embeds the job description with OpenAI and queries a Pinecone index for up to three matching problems.
- [Interview](src/screens/Interview/index.js) puts the problem, editor and coaching conversation side by side. The [compiler component](src/components/Editor/Compiler.js) submits code to an external execution service and polls for the result.
- [Report](src/screens/Report/index.js) groups feedback into technical and verbal scores, suggests related problems and stores the report and transcript in Supabase.

## Archive limits

This repository covers individual interview practice. The React client expects a populated problem index, a Supabase user table and external model and code execution services. Opening `/interview` directly skips the problem data passed by the profile screen. To explore the UI in isolation, provide sample router state and mock the service calls. Keep private API keys on a server when reconnecting services.
