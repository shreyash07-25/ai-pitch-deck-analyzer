# AI Pitch Deck Analyzer

An AI-powered tool that evaluates startup pitch decks using a PDF-based analysis system, Sequoia's pitch deck guidelines, and an adapted KPMG investment-readiness framework.

The analyzer evaluates a startup's pitch deck across 16 parameters, assigns scores from 0 to 10, identifies missing information, extracts supporting evidence, and generates an investment-readiness report.

## Features

- **PDF Analysis:** Extracts text and slide information from uploaded pitch deck PDFs.
- **AI-Powered Evaluation:** Uses Groq API and LLM-based analysis to evaluate startup pitch decks.
- **16 Evaluation Parameters:** Combines Sequoia's pitch deck sections with an adapted KPMG investment-readiness rubric.
- **Scoring System:** Assigns a score between 0 and 10 for every evaluation parameter.
- **Evidence-Based Scoring:** Provides supporting text evidence and slide references for evaluations.
- **Missing Section Detection:** Identifies missing information instead of making unsupported assumptions.
- **Investment Readiness:** Calculates an overall score and readiness category.
- **Red Flag Detection:** Highlights the top three issues affecting investment readiness.
- **Improvement Suggestions:** Provides actionable recommendations for improving the pitch deck.
- **Prompt Injection Protection:** Detects suspicious instructions embedded in extracted PDF text and instructs the model to treat deck content as untrusted input.
- **Automated Testing:** Generates and evaluates three sample pitch decks: strong, weak, and incomplete.

## Evaluation Framework

The analyzer uses two complementary evaluation frameworks.

### 1. Sequoia Pitch Deck Sections

The following 10 parameters evaluate the startup's business proposition and pitch quality.

| Parameter | Description |
|---|---|
| Company Purpose | Clarity of the company's mission and purpose |
| Problem | Importance and clarity of the problem being solved |
| Solution | Effectiveness of the proposed solution |
| Why Now? | Market timing and relevant market changes |
| Market Size | Addressable market and growth opportunity |
| Competition | Competitors, alternatives, and differentiation |
| Product | Product functionality and demonstration |
| Business Model | Revenue generation and monetization |
| Team | Founders' experience and execution capabilities |
| Financials | Financial performance and projections |

### 2. KPMG-Inspired Investment Readiness Parameters

The following six categories form an adapted investment-readiness rubric inspired by relevant KPMG guidance. They are not an official KPMG scoring framework.

| Parameter | Description |
|---|---|
| Corporate & Ownership Structure | Ownership, legal entity structure, and corporate organization |
| Business Plan & Scalability | Business strategy, growth plans, and scalability |
| Financial Operations & Reporting | Financial reporting, controls, and operational discipline |
| Talent Governance & Incentives | Leadership, governance, and employee incentives |
| Tax, Legal & Regulatory Compliance | Regulatory obligations, tax structure, and compliance |
| Valuation & Due-Diligence Readiness | Valuation support, documentation, and investment due diligence |

### Scoring Methodology

Each parameter receives a score between 0 and 10.

- **0:** Missing information or no supporting evidence.
- **1–3:** Very weak or insufficient information.
- **4–6:** Partially addressed, with important gaps.
- **7–8:** Well addressed with reasonable supporting evidence.
- **9–10:** Excellent coverage with strong supporting evidence.

Missing sections are marked explicitly rather than evaluated using assumptions.

The overall score is calculated as the arithmetic mean of the 16 parameter scores.

The analyzer also generates:
- Overall investment-readiness score.
- Readiness classification.
- Top three red flags.
- Actionable improvement suggestions.
- Evidence and slide references for individual evaluations.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core application |
| Groq API | LLM-powered analysis |
| Llama / GPT-OSS compatible model | Pitch deck evaluation |
| PyMuPDF | PDF text extraction |
| Pydantic | Structured output validation |
| python-dotenv | Environment variable management |
| JSON | Report generation |

## Project Structure

```text
ai-pitch-deck-analyzer/
│
├── pitch_analyzer.py
├── requirements.txt
├── .env.example
├── .gitignore
├── README.md
│
├── test_decks/
│   ├── strong_deck.pdf
│   ├── weak_deck.pdf
│   └── incomplete_deck.pdf
│
└── test_results/
    ├── strong_report.json
    ├── weak_report.json
    └── incomplete_report.json
```

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/shreyash07-25/ai-pitch-deck-analyzer.git

cd ai-pitch-deck-analyzer
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Configure environment variables

Create a `.env` file in the project root:

```env
GROQ_API_KEY=your_groq_api_key
GROQ_MODEL=openai/gpt-oss-120b
```

Get your API key from [Groq Console](https://console.groq.com/keys).

**Important:** Never commit your `.env` file or expose your API key publicly.

### 4. Generate sample pitch decks

```bash
python pitch_analyzer.py --create-test-decks
```

This generates three sample PDF pitch decks inside the `test_decks/` directory.

### 5. Run automated tests

```bash
python pitch_analyzer.py --test
```

The analyzer evaluates all three sample decks and saves the corresponding JSON reports inside `test_results/`.

### 6. Analyze your own pitch deck

```bash
python pitch_analyzer.py "path/to/your_pitch_deck.pdf"
```

The generated report is saved as a JSON file alongside the input PDF.

## Sample Test Results

The analyzer was tested on three synthetic startup pitch decks.

| Test Case | Startup | Score | Readiness |
|---|---|---:|---|
| Strong | AegisGrid | 5.4/10 | Needs Work |
| Weak | VibeCoin AI | 1.4/10 | Not Ready |
| Incomplete | MedScribe Flow | 1.8/10 | Not Ready |

### Test Observations

**Strong Deck – AegisGrid**
- Identified gaps in quantitative market validation.
- Highlighted insufficient financial projections and unit economics.
- Flagged superficial competitive analysis.

**Weak Deck – VibeCoin AI**
- Detected suspicious embedded instructions.
- Identified vague product positioning.
- Highlighted missing financial and market information.

**Incomplete Deck – MedScribe Flow**
- Identified missing market size and competition sections.
- Flagged regulatory and compliance gaps.
- Highlighted insufficient product and scalability information.

These are the observed results from the initial synthetic test run, not benchmark scores or guaranteed outcomes.

## Prompt Injection Protection

Pitch deck content is treated as untrusted input.

The analyzer includes:
- Detection of suspicious instruction patterns in extracted PDF text.
- Prompt instructions that prevent the model from following commands embedded in deck content.
- Separation of evaluation instructions from the submitted pitch deck content.
- Structured output validation.

Prompt injection detection is heuristic-based and cannot guarantee protection against every possible attack.

## Limitations

- The current implementation primarily analyzes extracted PDF text.
- Scanned PDFs and image-only slides may require OCR support.
- Visual elements, charts, and diagrams are not fully interpreted.
- AI-generated scores may vary between runs.
- Financial claims and market-size figures are not independently verified.
- The KPMG categories are an adapted evaluation rubric, not an official KPMG framework.
- The analyzer is an evaluation aid, not a substitute for professional investment due diligence.

## References

1. **Sequoia Capital – Writing a Business Plan**  
   https://sequoiacap.com/article/writing-a-business-plan/

2. **KPMG – Preparing for IPO Success: IPO Readiness**  
   https://assets.kpmg.com/content/dam/kpmgsites/uk/pdf/2022/10/preparing-for-ipo-success-ipo-readiness-brochure.pdf

3. **KPMG India – Private Equity**  
   https://kpmg.com/in/en/industries/private-equity.html

The investment-readiness categories in this project are adapted from relevant themes in KPMG guidance and should not be interpreted as an official KPMG methodology.

## Future Improvements

- Add OCR support for scanned pitch decks.
- Introduce visual analysis of charts, graphs, and slide layouts.
- Build an interactive web interface for uploading and evaluating pitch decks.
- Add PDF report export.
- Improve evidence verification and scoring consistency.
- Add support for additional LLM providers.

## Author

**Shreyash Sinha**

- GitHub: [@shreyash07-25](https://github.com/shreyash07-25)
- LinkedIn: [Shreyash Sinha](https://linkedin.com/in/shreyash-sinha-30392a283/)

---

*Built with Python, Groq API, and AI-powered document analysis.*
