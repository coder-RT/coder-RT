<div align="center">

# Rachit

Backend and distributed systems engineer, about 10 years in. I design and ship secure, AI-powered products end to end.

Building multi-tenant AI commerce on the side.

</div>

## Recognition 🏆

- **Lions Cave Grand Finale**, 1st place, Berlin, Jun 2026. Issued by Bayer A.G. Final among prior winners across Bayer and AskBio.
- **New HorAIzon**, Winner, Leverkusen, Apr 2026. Issued by Bayer A.G.
- **AskBio Hackathon**, Winner, Feb 2026. Issued by Bayer A.G.
- **Ingenuity Award**, Bayer AI Hackathon, Berlin, Jan 2026. Issued by Bayer A.G.
- **Built with Claude Life Sciences Hackathon**, Top 500, SeqIntel. Anthropic and Gladstone Institutes.

## Selected work 🛠️

**[Architecture Decoder](https://coder-rt.github.io/architecture-decoder/)** ([read the article](https://coder-rt.github.io/architecture-decoder/))<br>
Teams often treat ten architecture terms as competing options, when they really answer three separate questions: where code lives, what you deploy, and how code is arranged inside. I wrote this 11,000-word field guide to untangle them, so each decision gets made on its own terms. Every concept has a plain-language explanation, three depth levels, code examples, and a demo of what breaks without it. Single file, no build step.

**[RECALL](https://recall-ten-khaki.vercel.app)** ([recall-ten-khaki.vercel.app](https://recall-ten-khaki.vercel.app))<br>
A voice-first 3D memory of your home, built first for blind and low-vision people. Scan a room once with an iPhone, ask "where are my keys?", and get walked to them. Built solo in ten days for the Meta Global AI Developer Hackathon.

- **Pipeline:** LiDAR depth and ARKit poses feed MapAnything for a 3D map in metres. SAM 3.1 finds the objects, and RANSAC fits the floor and walls.
- **Grounding:** geometry decides every place and distance. Muse Spark Open only picks tools and words the answer, and code checks that answer against the tool results before it is spoken.
- **Navigation:** A* over a 10 cm occupancy grid, spoken as clock-face steps, with a camera and depth check on arrival.
- **Backend:** FastAPI and SQLite in a hexagonal architecture enforced in CI, with an OpenAPI spec that generates the server models and the Swift client.
- **Measured:** 2.3 s median from question to answer.

**[GhostSend.io](https://www.ghostsend.io)** ([ghostsend.io](https://www.ghostsend.io))<br>
Private file transfer straight from one browser to another. No account, no cloud copy.

- **Encryption:** AES-256-GCM on every chunk, and SHA-256 to verify every file on arrival. The master key stays in the URL fragment and never reaches a server; HKDF derives separate keys for room access, signaling, and files.
- **Passcode:** optional SPAKE2 (RFC 9382) with PBKDF2 stretching. It produces a fresh key for the files, hides file names until unlock, and locks the link after five wrong attempts.
- **Transfer:** WebRTC data channels, with ICE restarts for 75 seconds after a dropped connection. The signaling service keeps rooms in memory only and never handles files.
- **Developer tools (preview):** a [TypeScript SDK](https://www.npmjs.com/package/@ghostsend/sdk) for creating and checking links, and an [MCP server](https://www.npmjs.com/package/ghostsend-mcp) that lets AI tools check and hash local files without uploading them.

**SeqIntel**<br>
Start with a gene-therapy keyword or sequence. Get an FTO narrative and a landscape back. Work that takes 4 to 6 hours by hand finishes in under a minute. Alignments are checked against a shuffled-sequence noise floor. ESM Atlas searches more than 700 million proteins for novelty. ESMFold2 folds the lead variant in 3D. Built for Anthropic's Life Sciences Hackathon with Gladstone Institutes.

## More projects

**Opsvo**<br>
Multi-tenant AI commerce for the Indian market: WhatsApp-native ordering, a buyer storefront, and tenant isolation in one deployable service.

**code-RAG**<br>
A RAG agent for codebase understanding, architecture analysis, and infrastructure mapping.

## Currently

Working through where repo boundaries, deploy units, and internal structure get treated as the same decision, and writing that down.

## Contact 📫

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/rachit-thariani/)
[![Architecture Decoder](https://img.shields.io/badge/Architecture_Decoder-live-111827?style=flat)](https://coder-rt.github.io/architecture-decoder/)
