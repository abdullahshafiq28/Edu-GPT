## EduGPT

EduGPT is a lightweight teaching companion that combines LangChain agents with a Gradio front end. Given a subject, it first co-designs a detailed syllabus through a role-play conversation between two cooperating agents, then spins up an interactive instructor that teaches the learner step by step from that syllabus.

### Features
- **Auto-generated syllabi** – `generate_syllabus` runs a multi-agent brainstorming loop to turn a topic into a structured learning plan.
- **Guided instructor agent** – `teaching_agent` walks through the syllabus sequentially, remembering the chat history and pausing after every turn.
- **Two-tab UI** – one tab collects the target topic, the other hosts the live tutor chatbot built with Gradio.
- **OpenAI + LangChain stack** – uses `ChatOpenAI`, prompt templates, and controller chains to keep the instructor on track.

### Requirements
- Python 3.10+
- OpenAI API key with enough quota for `gpt-3.5-turbo` (or whichever chat model your LangChain install targets)
- `pip` or another package manager to install the dependencies listed in `requirements.txt`

### Quick Start
1. **Clone & enter the project**
   ```bash
   git clone <your-fork-or-clone-url>
   cd EduGPT-main
   ```
2. **Create a virtual environment (optional but recommended)**
   ```bash
   python -m venv .venv
   .\.venv\Scripts\activate          # Windows
   source .venv/bin/activate         # macOS/Linux
   ```
3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```
4. **Provide credentials**  
   Create a `.env` file in the project root:
   ```
   OPENAI_API_KEY=sk-...
   ```
   Both `generating_syllabus.py` and `teaching_agent.py` read this file at import time to populate `OPENAI_API_KEY`.
5. **Run the instructor UI**
   ```bash
   python src/run.py
   ```
   Gradio hosts two tabs: enter a topic on the first tab to seed the syllabus, then chat with the instructor on the second tab. Sharing is enabled by default (`share=True`) if you need a public link.

### Project Structure
```
.
├── src/
│   ├── generating_syllabus.py   # Multi-agent syllabus builder
│   ├── teaching_agent.py        # Instructor controller & chains
│   ├── run.py                   # Gradio UI wiring everything together
│   └── EduGPT.ipynb             # Notebook experiments
├── requirements.txt
├── Makefile                     # Optional dev-setup helpers
├── pyproject.toml               # Formatting config (Black)
├── LICENSE
└── README.md
```

### Development Notes
- The app expects `.env` to exist before any Python module is imported. Keep secrets out of version control.
- `make venv` (macOS/Linux) provisions a dev environment, installs editable dependencies, and sets up pre-commit hooks if you decide to track this repo with Git.
- Adjust temperatures/model choices in `generating_syllabus.py` and `teaching_agent.py` to trade off creativity vs. determinism.

### Next Steps
- Add evaluation harnesses to verify syllabus quality.
- Swap in alternative LLM backends via LangChain if you need on-prem or Azure OpenAI support.
- Extend the Gradio UI with progress tracking or lesson export.

### License
Distributed under the terms of the `LICENSE` file (MIT by default in this template). Please review before using the project commercially.
