<div align="center">

# RealOpenMythos

### The *actual* open-source repository of Mythos.

> *"Before it was a speculative PyTorch fanfic, `mythos` was a word that meant **myth**."*

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](https://opensource.org/licenses/MIT)
[![Cultures](https://img.shields.io/badge/Cultures-10%2B-blueviolet?style=for-the-badge)](./mythos)
[![Parameters](https://img.shields.io/badge/Parameters-0-success?style=for-the-badge&logo=brain)]()
[![GPU Required](https://img.shields.io/badge/GPU%20Required-No-brightgreen?style=for-the-badge&logo=nvidia)]()
[![Training Data](https://img.shields.io/badge/Training%20Data-5000%2B%20years-orange?style=for-the-badge&logo=scroll)]()
[![Peer Review](https://img.shields.io/badge/Peer%20Review-Millennia-red?style=for-the-badge)]()
[![Falsifiable](https://img.shields.io/badge/Falsifiable-No-lightgrey?style=for-the-badge)]()
[![Hype](https://img.shields.io/badge/Hype-Free-informational?style=for-the-badge)]()

[![Stars](https://img.shields.io/github/stars/you/RealOpenMythos?style=social)]()
[![Forks](https://img.shields.io/github/forks/you/RealOpenMythos?style=social)]()
[![Made with Words](https://img.shields.io/badge/Made%20with-Words-ff69b4?style=flat-square)]()
[![No Transformers](https://img.shields.io/badge/No-Transformers-9cf?style=flat-square)]()
[![Contains Actual Myths](https://img.shields.io/badge/Contains-Actual%20Myths-success?style=flat-square)]()

```
 ██████╗ ███████╗ █████╗ ██╗      ██████╗ ██████╗ ███████╗███╗   ██╗
 ██╔══██╗██╔════╝██╔══██╗██║     ██╔═══██╗██╔══██╗██╔════╝████╗  ██║
 ██████╔╝█████╗  ███████║██║     ██║   ██║██████╔╝█████╗  ██╔██╗ ██║
 ██╔══██╗██╔══╝  ██╔══██║██║     ██║   ██║██╔═══╝ ██╔══╝  ██║╚██╗██║
 ██║  ██║███████╗██║  ██║███████╗╚██████╔╝██║     ███████╗██║ ╚████║
 ╚═╝  ╚═╝╚══════╝╚═╝  ╚═╝╚══════╝ ╚═════╝ ╚═╝     ╚══════╝╚═╝  ╚═══╝
        ███╗   ███╗██╗   ██╗████████╗██╗  ██╗ ██████╗ ███████╗
        ████╗ ████║╚██╗ ██╔╝╚══██╔══╝██║  ██║██╔═══██╗██╔════╝
        ██╔████╔██║ ╚████╔╝    ██║   ███████║██║   ██║███████╗
        ██║╚██╔╝██║  ╚██╔╝     ██║   ██╔══██║██║   ██║╚════██║
        ██║ ╚═╝ ██║   ██║      ██║   ██║  ██║╚██████╔╝███████║
        ╚═╝     ╚═╝   ╚═╝      ╚═╝   ╚═╝  ╚═╝ ╚═════╝ ╚══════╝
```

</div>

---

## Why this repo exists

Every few weeks, the same script runs:

1. A major lab ships a new closed model. Weights are private. Architectural details are partial.
2. Within days, a repository appears on GitHub called `OpenSomething` — a speculative re-implementation built from what little the paper says, plus vibes.
3. It is announced with language like *"reverse-engineered,"* *"reconstructed,"* *"cracked,"* *"matches the original."* None of these claims are falsifiable — **the original is closed, so nothing can be checked against it.**
4. Aggregator blogs pick it up. Their headlines quietly drop the word *speculative*. Tech Twitter does the rest.
5. The star count spikes. The hype peaks. The repo is never trained past toy scale. Two months later, nobody remembers.

This is the ***`open-XXX` cargo cult***. Take the prefix of the closed thing you want to ride. Publish your own best guess at it. Describe the guess in confident language. Let the ecosystem launder it.

It isn't really *open-source* in the sense the word used to have. **OpenSSL** is open-source. **OpenStreetMap** is open-source. **OpenBSD** is open-source. *"Open-[name-of-the-closed-thing-we-can't-see]"* is **marketing wearing the costume of open-source**, benefiting from the brand equity of the real thing.

We just watched this cycle run on a project called **[OpenMythos](https://github.com/kyegomez/OpenMythos)** — a PyTorch repository that positioned itself as a first-principles reconstruction of Anthropic's *Claude Mythos*. The repo's own prose was actually reasonably hedged. The **ecosystem around it** wasn't. Within 48 hours, aggregator headlines had converted *"a plausible guess in code"* into *"reverse-engineered Claude Mythos"* and *"open-source clone matches 1.3B model."* No weights were leaked. No head-to-head benchmark against the real thing is even possible. Nobody knows anything new. And yet a hype wave happened anyway.

**This repository is not about any particular person.** It is about a pattern that has played out under many names — Open-this, Open-that, the weekly "we-open-sourced-[closed model]" post on Hacker News — and that, cumulatively, degrades what "open-source" means. Every one of those projects makes it a little harder for genuinely open work to be heard through the noise.

So we did a thing that — we hope — is the opposite of the cargo cult:

> **`mythos` (μῦθος)** is a Greek word. It means ***story***. ***Myth***. A structured way humans have explained the world for five thousand years — gods on mountains, serpents in oceans, underworlds where souls are weighed against feathers.
>
> If you want the real **OpenMythos** — the actual, original, public-domain, peer-reviewed-by-every-generation-that-ever-lived corpus of `mythos` — **you are in the right place.**

No transformers. No benchmarks. No venture capital. No hype half-life. Just stories.

---

## The Mythos

Ten curated chapters covering the great mythologies of the world. Each is a standalone Markdown document — no dependencies, no CUDA, no `pip install`.

| # | Tradition | Region | File |
|---|-----------|--------|------|
| 01 | **Greek Mythology** — Olympians, heroes, tragedy | Mediterranean | [mythos/01-greek-mythology.md](./mythos/01-greek-mythology.md) |
| 02 | **Norse Mythology** — Æsir, Vanir, Ragnarök | Scandinavia | [mythos/02-norse-mythology.md](./mythos/02-norse-mythology.md) |
| 03 | **Egyptian Mythology** — Ra, Osiris, the Duat | Nile Valley | [mythos/03-egyptian-mythology.md](./mythos/03-egyptian-mythology.md) |
| 04 | **Mesopotamian Mythology** — Anu, Enki, Gilgamesh | Fertile Crescent | [mythos/04-mesopotamian-mythology.md](./mythos/04-mesopotamian-mythology.md) |
| 05 | **Chinese Mythology** — Pangu, Nüwa, the Jade Emperor | East Asia | [mythos/05-chinese-mythology.md](./mythos/05-chinese-mythology.md) |
| 06 | **Japanese Mythology** — Amaterasu, Susanoo, the Kami | Japan | [mythos/06-japanese-mythology.md](./mythos/06-japanese-mythology.md) |
| 07 | **Hindu Mythology** — Trimurti, Devi, the cosmic cycles | South Asia | [mythos/07-hindu-mythology.md](./mythos/07-hindu-mythology.md) |
| 08 | **Celtic Mythology** — Tuatha Dé Danann, the Otherworld | British Isles & Gaul | [mythos/08-celtic-mythology.md](./mythos/08-celtic-mythology.md) |
| 09 | **Mesoamerican Mythology** — Quetzalcoatl, the Popol Vuh | Mexico & Central America | [mythos/09-mesoamerican-mythology.md](./mythos/09-mesoamerican-mythology.md) |
| 10 | **Yoruba Mythology** — Olodumare, the Orishas | West Africa & the Diaspora | [mythos/10-yoruba-mythology.md](./mythos/10-yoruba-mythology.md) |

---

## Benchmarks

Comparing a typical `open-XXX` speculative-reimplementation project against this repository:

| | **A typical `open-XXX` project** | **RealOpenMythos** |
|---|---|---|
| Reconstructs | Something no one outside the lab can verify | Nothing — these *are* the originals |
| Evidence for claims | The paper, plus vibes | Clay tablets, epic poems, temple inscriptions, living practice |
| Parameters | 770M | Zero |
| Falsifiable | No (the real thing is closed) | Yes (go read Hesiod) |
| Peer review | Aggregator upvotes | Millennia of continuous scholarship |
| GPU hours | Many | None |
| Relationship to the original | Speculative reimplementation | Authored by the humans who lived it |
| Runtime | PyTorch 2.x | Your eyeballs |
| Context window | 8k tokens | The entire human imagination |
| Expected time until forgotten | ~60 days | ~3,000 years and counting |
| Inference cost | Cloud credits | $0.00 |
| Actually contains `mythos` | No | Yes |

---

## Quickstart

```bash
git clone https://github.com/you/RealOpenMythos.git
cd RealOpenMythos
cat mythos/01-greek-mythology.md
```

That's it. No `requirements.txt`. No `config.yaml`. No `wandb` login.

---

## FAQ

**Q: Does this repo contain any machine-learning code?**
A: No. That is the point.

**Q: Is this personal?**
A: No. No individual developer is the target here. The target is a **pattern** — the pattern of releasing speculative work with reverse-engineered-sounding framing, then letting aggregator headlines launder speculation into fact. Many people have done versions of this under many `open-XXX` names; many more will. Each instance makes genuine open-source work a little harder to hear. We wrote real mythology as the counter-move, not a diss track.

**Q: Aren't you piggybacking on OpenMythos for attention the same way you accuse it of piggybacking on Claude?**
A: Fair point, and partially guilty. The name *RealOpenMythos* is a deliberate pun, and the repo exists because the hype wave was visible. The difference, we'd argue, is that the content inside this repo **delivers exactly what the label says**: actual *mythos*. You can verify that by reading it. That's the test we wish more `open-XXX` projects would be held to.

**Q: Is the mythology in here accurate?**
A: Each chapter cites its primary sources (the *Theogony*, the *Eddas*, the *Popol Vuh*, the *Kojiki*, etc.) and standard secondary scholarship. Myths have variants by region and era; we flag the major ones. Corrections and pull requests are welcome — from actual experts, not from scrapers.

**Q: Will there be a v2?**
A: Only if more mythologies are contributed. There is no roadmap. There are no release notes. There is no Discord.

**Q: Can I use this to train a model?**
A: You can, but every one of these stories is already in every major pretraining corpus on Earth. You'd be retraining on Homer. Read the primary sources instead.

---

## Contributing

Pull requests welcome, provided they:

1. Are written in clear, respectful English.
2. Cite primary sources (sagas, epics, sutras, codices, oral transcriptions — whatever applies).
3. Do **not** flatten living traditions into past-tense curiosities. Many of these mythologies (Hindu, Shinto, Yoruba, Mesoamerican, Celtic revival) are living religious practices, not dead folklore.
4. Do **not** claim to "reverse-engineer" anything.

Good candidates for new chapters:
- Polynesian / Hawaiian (Māui, Pele)
- Finnish (the *Kalevala*)
- Slavic (Perun, Veles, Baba Yaga)
- Aboriginal Australian Dreaming
- Inuit / circumpolar traditions
- Persian / Zoroastrian (the *Shahnameh*)

---

## License

**MIT** for the code and prose in this repository.

The underlying myths are — and always have been — the shared inheritance of humanity. No license required for those. They were open-source before the term existed.

---

<div align="center">

*"The truest stories are the ones we tell ourselves about where we came from.*
*Everything else is commentary."*

**— RealOpenMythos**

</div>
