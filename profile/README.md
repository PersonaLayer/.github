# PersonaLayer: Persona-Informed AI-Driven Web Interface Adaptation

PersonaLayer is an open-source framework that uses large language models (LLMs) to adapt live web interfaces to users' perceptual, motor, cognitive, behavioral, and situational needs. It is part of the doctoral research of Emirhan Aksu (Hanyang University, 2026).

> To cite PersonaLayer, please use the [dissertation](https://hanyang.dcollection.net/srch/srchDetail/200001007231?localeParam=en) (see **Citation** below).

Website: [personalayer.org](https://personalayer.org/)

## Components

### 1. PL_WebAssist (Chrome extension)
A Manifest V3 Chrome extension that applies AI-generated CSS and JavaScript adaptations to the page you are viewing, based on a UX persona you select (or describe yourself).

```
PL_WebAssist/
├── manifest.json   # extension configuration
├── sidepanel/      # persona selection and controls
├── content/        # page adaptation scripts
├── background/     # service worker
├── lib/            # LLM client (OpenRouter)
└── assets/         # the 45 UX personas (ux-profiles.json)
```

**Install:** open `chrome://extensions`, turn on *Developer mode*, click *Load unpacked*, select the `PL_WebAssist` folder, then enter your OpenRouter API key in the side panel.

### 2. PL_WebEval (benchmarking tool)
A Python tool that runs persona-based adaptations on live websites through a bundled Playwright MCP browser server, captures baseline and adapted screenshots, and records the model's self-assessed scores (accessibility, text readability, visual complexity) as CSV files for analysis. Installation and options are in the [PL_WebEval README](https://github.com/PersonaLayer/PL_WebEval#installation).

```bash
git clone https://github.com/PersonaLayer/PL_WebEval.git
cd PL_WebEval
pip install -e .
pip install mcp
pl-webeval-setup-mcp
cp .env.example .env      # then put your own OpenRouter key in .env; never commit it
python run_evaluation.py --testcases data/test_cases.csv --output results/my_run
```

## The 45 UX personas (8 categories)

| Category | Personas | Examples |
|---|---|---|
| Visual Accessibility | 5 | Low Vision, Color Blindness, Photophobia (Light Sensitivity) |
| Motor & Navigation Support | 4 | Reduced Dexterity, Keyboard-Only Navigator |
| Cognitive & Neurodivergent UX | 10 | Neurodivergent (Autism, ADHD), Reading Disorders (Dyslexia), High Cognitive Load Sensitivity |
| Personalization-Oriented Personas | 8 | Minimalist UX Seeker, Power User, Offline-Slow Internet Mode |
| Behavioral & Emotional UX | 13 | Anxious User, Impatient User, Curious Explorer |
| Hearing & Media Accessibility | 2 | Visual Notifications, Captions & Transcripts |
| General Safety | 2 | No Autoplay Media, Seizure-Safe Mode |
| Input Style | 1 | Voice-Only User |

The taxonomy combines LLM-generated personas with personas derived from WCAG 2.2 accessibility needs.

## Study

In the study reported in the dissertation, PL_WebEval ran **270 adaptation scenarios** (45 personas × 2 Korean e-commerce websites × 3 models: Llama-4-Maverick, Gemini-2.5-Flash, Claude-Sonnet-4) in November 2025, and six UX/UI experts gave 1,620 ratings of the adapted pages, blind to the model.

The main finding: the models' **self-assessed scores did not track the expert ratings**. The model reporting the largest self-assessed improvements received the lowest expert ratings, and persona identity explained more variance in expert ratings than model choice. Automated self-scoring should therefore complement, not replace, human evaluation.

The benchmark results are in the [PL_WebEval repository](https://github.com/PersonaLayer/PL_WebEval/tree/main/study_data); the expert ratings are available from the authors on reasonable request.

## Citation

```bibtex
@phdthesis{aksu2026dissertation,
  author = {Aksu, Emirhan},
  title  = {The Use of Artificial Intelligence in Web Interface Evaluation and Adaptation for Personalized Web Experiences},
  school = {Hanyang University},
  year   = {2026},
  url    = {https://hanyang.dcollection.net/srch/srchDetail/200001007231}
}
```

## License

Apache License 2.0. See the `LICENSE` file in each repository.
