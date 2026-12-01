# PersonaLayer: Persona-Informed AI-Driven Web Interface Adaptation

PersonaLayer is an open-source framework that uses large language models (LLMs) to adapt live web interfaces to users' perceptual, motor, cognitive, behavioral, and situational needs. It is part of the doctoral research of Emirhan Aksu (Hanyang University, 2026).

> To cite PersonaLayer, please use the dissertation (see **Citation** below).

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
A Python and Playwright tool that runs persona-based adaptations on live websites in headless Chromium, captures baseline and adapted screenshots, and records the model's self-assessed scores (accessibility, text readability, visual complexity) as CSV files for analysis.

```bash
cd PL_WebEval
pip install -e .
export OPENROUTER_API_KEY="..."   # your own key; never commit it
python run_evaluation.py --testcases data/test_cases.csv
```

## The 45 UX personas (8 categories)

| Category | Personas | Examples |
|---|---|---|
| Visual Accessibility | 5 | Low Vision, Color Blindness, Photophobia |
| Motor & Navigation | 4 | Reduced Dexterity, Keyboard-Only User |
| Cognitive & Neurodivergent | 10 | ADHD, Dyslexia, High Cognitive Load Sensitivity |
| Personalization-Oriented | 8 | Minimalist, Power User, Offline-Slow Internet Mode |
| Behavioral & Emotional | 13 | Anxious User, Impatient User, Explorer |
| Hearing & Media | 2 | Visual Notifications, Captions & Transcripts |
| General Safety | 2 | No Autoplay, Seizure-Safe Mode |
| Input Style | 1 | Voice-Only User |

The taxonomy combines LLM-generated personas with personas derived from WCAG 2.2 accessibility needs.

## Study

In the study reported in the dissertation, PL_WebEval ran **270 adaptation scenarios** (45 personas × 2 Korean e-commerce websites × 3 models: Llama-4-Maverick, Gemini-2.5-Flash, Claude-Sonnet-4) in November 2025, and six UX/UI experts rated the adapted pages blind to the model. The study data are available from the authors on reasonable request.

## Citation

```bibtex
@phdthesis{aksu2026dissertation,
  author = {Aksu, Emirhan},
  title  = {The Use of Artificial Intelligence in Web Interface Evaluation and Adaptation for Personalized Web Experiences},
  school = {Hanyang University},
  year   = {2026}
}
```

## License

Apache License 2.0. See the `LICENSE` file in each repository.
