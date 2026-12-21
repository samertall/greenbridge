# GreenBridge | Green Lending Studio

GreenBridge is an interactive green-finance concept prototype for the Green Finance Corporate Challenge. It demonstrates a bank-controlled workflow for financing case intake, green activity screening, evidence readiness, human review, and impact monitoring.

**Status:** Early-stage browser prototype using synthetic data. It does not make lending decisions, certify taxonomy alignment, or handle real customer information. The proposed 90-day PoC is conditional on bank approval, signed scope, sandbox access, and required expertise.

## Live demo

- [GreenBridge production demo](https://greenbridge-smoky.vercel.app/)
- [Interactive wireframes — new screening](https://greenbridge-smoky.vercel.app/#new)

## Challenge documentation

- [Application Guide](docs/00_GreenBridge_Application_Guide.pdf)
- [Project Scope](docs/01_GreenBridge_Project_Scope.pdf)
- [Challenge Pitch Deck](docs/02_GreenBridge_Challenge_Pitch_Deck.pdf)
- [Functional Requirements](docs/03_GreenBridge_Functional_Requirements.pdf)
- [Process Flow](docs/04_GreenBridge_Process_Flow.pdf)
- [Technical Architecture](docs/05_GreenBridge_Technical_Architecture.pdf)

The application guide is a draft for the applicant, not a sixth mandatory challenge upload. All PDFs are stored in GitHub; only the static prototype under `public/` is deployed to Vercel.

## Run locally

No package installation needed. Serve the `public/` directory with any static HTTP server (for example, `python3 -m http.server 8000 --directory public`) and open http://localhost:8000. Use the New case workflow at `/#new` to explore the interactive wireframes.

Built by [Samer Tallauze](https://github.com/samertall).
