# Momento

**A private reading app that shows how two people read the same passage: where they resonate, where they contradict, and where they diverge, in thought and in feeling.**

Book ratings say little about another reader. In Momento you capture a passage that moved you and write what you think and feel about it. A two-agent LLM engine compares your reading with another reader's, claim by claim, and matches you with the readers who read closest to you.

**[Live demo](https://santhoshkchandrasekar.github.io/momento-demo/)** · **[Demo film](https://youtu.be/0OZ2RS7UP_U)** · **[ML pipeline and MLOps code](https://github.com/santhoshkchandrasekar/Momento)** · **[2nd place certificate](Santhosh-MLOPS-Expo-2nd-place-Certificate.pdf)**

<p align="center"><a href="https://santhoshkchandrasekar.github.io/momento-demo/"><img src="img/worth-screenshot.jpg" width="100%" alt="A Momento match card: one reader's closeness to you on Pride and Prejudice, with 72% resonance in thought and 58% in feeling"></a></p>

**Placed 2nd of 30 teams** at a Google-sponsored MLOps Expo, Northeastern University, April 2026. Built in IE 7374 MLOps (Group 23).

## What this repository is

This is the app people see: the React front end, served as a static site on GitHub Pages. The compatibility model, data pipeline, CI/CD and monitoring live in the [Momento](https://github.com/santhoshkchandrasekar/Momento) repository.

The demo runs on 50 synthetic reader personas across five public-domain books (Frankenstein, Pride and Prejudice, The Great Gatsby, Jane Eyre, Sherlock Holmes), so you can try it without an account holding anyone's real reading.

## How the matching works

1. **Capture.** You snip a passage and write your momento: what you think and feel about it.
2. **Decompose.** The first agent (Gemini 2.5 Flash) breaks each momento into two to four weighted sub-claims, each anchored to a quote from the reader's own words, each with an emotional mode.
3. **Score.** The second agent compares two readers' sub-claims on two independent axes, Think and Feel, and marks each pair Resonant, Contradicting or Diverging.
4. **Aggregate.** Code turns those verdicts into percentages per passage, per book and per reader pair. The match card above is that output.

## What guards it

- **Five input gates** before any text reaches the model: prompt injection, PII, profanity, spam and quality.
- **A release gate in CI/CD.** A five-stage GitHub Actions workflow (test, validate and bias check, build, rollback check, deploy) blocks a release when confidence, schema pass rate or error rate regress, and rolls back to the last stable image.
- **Bias checks** by gender and readership type, before preprocessing and again on model outputs.
- **Monitoring.** Custom Google Cloud Monitoring metrics, a Grafana dashboard, and an alert that can trigger a retrain.

## Stack

| Layer | What it uses |
|---|---|
| Front end (this repo) | React, compiled to one static bundle; Firebase Auth |
| API | FastAPI on Cloud Run, Cloud SQL (PostgreSQL), BigQuery |
| Model | Gemini 2.5 Flash, two agents plus a code aggregator, Bradley-Terry rankings |
| Pipeline | Airflow, TFDV, DVC, MLflow |
| Release | GitHub Actions, Artifact Registry, Docker |

## Run it locally

```bash
python3 -m http.server 4173
# open http://127.0.0.1:4173/
```

After editing anything under `src/`, rebuild the bundle first:

```bash
node scripts/build-v64.js
```

Screen-by-screen behaviour is documented in [FUNCTIONAL_SPEC.md](FUNCTIONAL_SPEC.md).

## Team

Momento was originated by Santhoshkumar Chandrasekar, who designed the two-agent compatibility engine and the product. Built with the Group 23 team.

[iamsanthosh.com](https://iamsanthosh.com) · [LinkedIn](https://www.linkedin.com/in/santhoshkumarchand)
