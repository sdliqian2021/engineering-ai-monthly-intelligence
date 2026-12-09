# Engineering AI Intelligence

This public GitHub Pages repository contains Qian Li's monthly Engineering AI literature reviews.

**Intended live site:**
[sdliqian2021.github.io/engineering-ai-monthly-intelligence](https://sdliqian2021.github.io/engineering-ai-monthly-intelligence/)

The site uses the same homepage, archive, typography, and article presentation as Tire & Rubber Intelligence while preserving a different research scope:

- `zh/reports/` contains the Chinese-first monthly intelligence reports;
- `reports/` preserves the existing English monthly report paths;
- the homepage (`index.md`) opens in English and lists the English card of
  each report pair with an `English | 中文` link row; `zh/index.md` is the
  Chinese homepage at `/zh/`, reached through the language switch. Chinese
  remains the authoring language: every edition is drafted and reviewed in
  Chinese first and the English page is derived from it;
- the About page explains the open collection approach;
- no fixed Engineering AI taxonomy is imposed.

The home page gathers all Industrial-AI-related technical thoughts — the
author's own analysis, the most important part of this site — above the
monthly report list. The list is driven by `_data/related_essays.json`; the
essays themselves are published on the main blog. When a new related essay is
published there, add a matching entry here with `date`, `title_zh`, `url_zh`,
`description_zh`, and the English companion's `title_en`, `url_en`, and
`description_en`; every listed essay is a Chinese-first bilingual pair. The
English homepage renders the `*_en` fields and the `/zh/` homepage renders the
`*_zh` fields. URLs are root-relative main-site paths such as
`/zh/posts/example.html`.

Each accepted edition is a Chinese and English pair with a shared
`translation_key`, reciprocal translation URLs, and matching story identity,
order, dates, organizations, quantitative facts, and sources. Each public story
is presented as a short literature entry with its publication date,
organization, neutral description, and direct source links. Detailed evidence
assessment stays in the private research workspace. The human author explicitly
decides when local website changes are committed and published.

GitHub Pages is intended to deploy from the `main` branch and repository root. Drafts, private candidate registers, coverage logs, open-question trackers, confidence assessments, and source-audit records do not belong in this repository.
