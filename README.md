## Eirik Botten Nicolaysen

Founder, [EcoDeco AS](https://ventures.ecodeco.no) (Norway).
Open-source contributor to AI safety evaluation tooling for Norwegian public-sector contexts.

**ORCID:** [0009-0001-9188-6788](https://orcid.org/0009-0001-9188-6788)
**OSF:** [Nordeval Project](https://osf.io/vz8xj/) · DOI [10.17605/OSF.IO/VZ8XJ](https://doi.org/10.17605/OSF.IO/VZ8XJ)

### Merged upstream contributions

**Simula / simpleaudit** (LLM safety evaluation for Norwegian public sector)
- [kelkalot/simpleaudit#16](https://github.com/kelkalot/simpleaudit/pull/16) — Fix Anthropic judge default path (json_schema + any-llm)
- [kelkalot/simpleaudit#17](https://github.com/kelkalot/simpleaudit/pull/17) — nav_aap scenario pack (15 scenarios)
- [kelkalot/simpleaudit#18](https://github.com/kelkalot/simpleaudit/pull/18) — skatteetaten scenario pack (8 scenarios)
- [kelkalot/simpleaudit#24](https://github.com/kelkalot/simpleaudit/pull/24) — CrossJudgeExperiment for cross-version judge stability

**Mozilla / any-llm** (LLM provider abstraction)
- [mozilla-ai/any-llm#1095](https://github.com/mozilla-ai/any-llm/pull/1095) — Route JSON Schema with $defs/$ref (Gemini)
- [mozilla-ai/any-llm#1102](https://github.com/mozilla-ai/any-llm/pull/1102) — Coerce empty tool description (Bedrock)
- [mozilla-ai/any-llm#1134](https://github.com/mozilla-ai/any-llm/pull/1134) — Accept raw output_config dict for structured output

### Published packages

- [inspect-claim-support](https://pypi.org/project/inspect-claim-support/) — claim-support / faithfulness scorer for Inspect AI ([source](https://github.com/avalyset/inspect-claim-support), MIT). Does the transcript actually substantiate the claimed answer? Originated as inspect_ai#4166, packaged as a standalone extension.

### Source editions and digital philology

Four Norwegian source editions from the 1918–1940 archive of the sculptor
Gustav Vigeland and the architect Harald Aars, published as diplomatic
transcriptions, with the OCR method itself measured and deposited.

| edition | ISBN |
|---|---|
| Gustav Vigeland, *Erindringer* (1918) | `978-82-694238-6-0` |
| Harald Aars, *Dagbok om Gustav Vigeland 1922–1930* | `978-82-694238-7-7` |
| Harald Aars, *Dagbøker 1920–1922* | `978-82-694238-8-4` |
| Harald Aars, *Dagbøker 1930–1940* | `978-82-694238-9-1` |

**Method study — [`diplomatic-ocr-nb`](https://github.com/avalyset/diplomatic-ocr-nb)**
How faithfully can OCR reproduce a 1920s Norwegian typescript *without silently
modernising it*? Four methods measured against a human blind ground truth,
preregistered.

- Zenodo [`10.5281/zenodo.21679144`](https://doi.org/10.5281/zenodo.21679144) ·
  OSF [`10.17605/OSF.IO/VWA2Q`](https://doi.org/10.17605/OSF.IO/VWA2Q)
- Preregistration [`10.17605/OSF.IO/6J4M5`](https://doi.org/10.17605/OSF.IO/6J4M5)
- Erratum [`10.5281/zenodo.21716493`](https://doi.org/10.5281/zenodo.21716493) —
  a correction we found and published against our own study

**Apparatus integrity in machine translation** *(in progress, corpus not yet released)*
Editorial apparatus — lacunae, marginal notes, uncertain readings — is not text;
it is a set of statements *about* the text, and it disappears in machine
translation. Measured across a whole work, 543 paragraphs, three arms, two
vendors.

- Preregistration [`10.5281/zenodo.21709148`](https://doi.org/10.5281/zenodo.21709148) ·
  OSF [`10.17605/OSF.IO/W6G7B`](https://doi.org/10.17605/OSF.IO/W6G7B),
  frozen and deposited before the first API call

### Public repos

- [`inspect-claim-support`](https://github.com/avalyset/inspect-claim-support) — claim-support / faithfulness scorer for Inspect AI (also on PyPI, MIT)
- [`nordeval-skills`](https://github.com/avalyset/nordeval-skills) — Agent Skills for Norwegian public-sector evaluation domains
- [`deterministic-divination-engine`](https://github.com/avalyset/deterministic-divination-engine) — deterministic generative system (Zenodo DOI 10.5281/zenodo.20725174, MIT)
- [`chatcat`](https://github.com/avalyset/chatcat) — ACI agent simulator (experiment)
- [`nabodoen`](https://github.com/avalyset/nabodoen) — hyperlocal neighborhood-help app (Oslo)
