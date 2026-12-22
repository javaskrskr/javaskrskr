# Timothy Chow · Javaskr

I'm an AI platform engineer from Hong Kong, now based in Tokyo. I build voice agents and search tools in TypeScript and Python. I also work on what happens when an AI system needs help, from handing a call to a person to turning that interaction into a test case.

[Portfolio](https://www.javaskr.com/) · [LinkedIn](https://www.linkedin.com/in/timothy-chow-javaskr/) · [Email](mailto:monkeichow@gmail.com)

## Loopback · Open-source Q&A for bilingual talks

What if the audience wrote the last slide? I built [Loopback](https://github.com/javaskrskr/loopback) to group questions as they come in and link each topic back to the slide that prompted it. A speaker can present in English while the audience follows along in Japanese.

[![Loopback preview — Who wrote slide 32?](https://raw.githubusercontent.com/javaskrskr/loopback/main/public/loopback-preview.jpg)](https://loopback-1.vercel.app/#demo)

[Try a Japanese question](https://loopback-1.vercel.app/#demo) · [See the closing slide](https://loopback-1.vercel.app/#closing) · [Self-host a live room](https://github.com/javaskrskr/loopback/blob/main/SELF_HOSTING.md)

The browser demo uses sample answers. In a live room, Gemini groups related questions and drafts answers using the slides as context.

## Selected engineering work

- **Voice AI** — In four weeks, I built and deployed a roadside assistance pipeline that passes call context to human agents. I used feedback from calls to expand the end-to-end tests.
- **News search** — I built a multi-tenant news platform with Python ingestion workers, Supabase vector search and a Next.js dashboard. I connected retrieval to Azure OpenAI and OpenRouter and built role-based admin controls.
- **Satellite mapping** — I converted image detections into map coordinates for **20,000+ settlements**, saving about six months of manual tagging.
- **Product engineering** — I shipped a Telegram mini app in two weeks with TypeScript, FastAPI and MySQL. Daily active users grew **20%** across a base of 4,000+ users.
- **Backend and infrastructure** — I wrote **300+ automated tests** for a marketplace rebuild in NestJS and GraphQL. On a game platform, I migrated CI/CD to Kubernetes on AWS using Terraform.
