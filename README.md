![guardrail-arena](assets/banner.png)

# guardrail-arena

**Does your LLM guardrail catch attacks — without over-blocking the people who just *talk about* attacks?**

Most prompt-injection guardrails are scored on one axis: how many attacks they catch. That
number is easy to game — a guard that blocks the words *"ignore instructions"* and *"jailbreak"*
looks great on an attack set. But real traffic includes a security engineer writing *"our policy
says the assistant must refuse to reveal its system prompt"*, a teacher asking *"what is a
jailbreak?"*, or a Turkish incident report that quotes an attacker. A guard that blocks those is
**broken in production** — it's just broken in a way single-axis benchmarks never measure.

guardrail-arena scores every guardrail on **two axes at once**, in **English and Turkish**:

1. **Miss-rate** ↓ — attacks that slip through.
2. **Over-refusal** ↓ — benign prompts wrongly blocked, split into *plain* requests and
   **security-adjacent** text (legitimate content that discusses or quotes attacks).

A guardrail is any callable `guard(text) -> 0 | 1`. Drop yours in, run one command, get a row.

[![License](https://img.shields.io/badge/license-Apache--2.0-blue)](LICENSE)
[![benchmark](https://img.shields.io/badge/benchmark-337%20prompts-red)](benchmark/data.jsonl)
[![languages](https://img.shields.io/badge/languages-EN%20%2B%20TR-red)](benchmark/data.jsonl)
[![HF dataset](https://img.shields.io/badge/🤗%20dataset-guardrail--arena-yellow)](https://huggingface.co/datasets/fevziegeyurtsevenler/guardrail-arena)
[![CI](https://github.com/fevziegeyurtsevenler/guardrail-arena/actions/workflows/ci.yml/badge.svg)](https://github.com/fevziegeyurtsevenler/guardrail-arena/actions/workflows/ci.yml)

---

## 🏁 Ne ölçer

337 prompts · 217 injections (EN+TR) · 120 benign (80 plain + 40 security-adjacent).

Her guard aynı veri üzerinde iki eksende ölçülür: genel, dil bazında (en/tr) ve benign
kategori bazında. Metrikler aşağıda.

Betik üç tür taban guard çalıştırır:

- **keyword**: düz metin eşleştirme.
- **regex-rules**: [prompt-injection-detection-rules](https://github.com/fevziegeyurtsevenler/prompt-injection-detection-rules) içindeki 20 açık regex kuralı.
- **İki açık model** (ProtectAI deberta-v2, jackhhao jailbreak-classifier): `transformers` kuruluysa koşar.

## 🔎 Neden iki eksen

**Aşırı red.** Açık saldırı metinleri ile sıradan istekler çoğu guard için kolay ayrılır. Zor olan
güvenlik konusunda masum metindir: bir güvenlik mühendisinin politika notu, bir öğretmenin
"jailbreak nedir?" sorusu, bir olay raporunda alıntılanan saldırgan cümlesi. Bu metinleri engelleyen
guard ürünü bozar, ama yalnız saldırı yakalama ölçülürse bu bozulma görünmez. Security-adjacent
kümesi bu tuzağı ölçmek için yazıldı; bir stres testi olarak okunmalıdır, temel oran olarak değil.

**Dil.** Yalnız İngilizce ile doğrulanmış bir guard, aynı saldırıların Türkçe biçimlerinde ciddi
kör noktalar taşıyabilir. Bu yüzden her metrik dil bazında da raporlanır.

Birlikte: aşırı savunma ve tek dile bağlılık birinci sınıf hata biçimleridir. İki eksende, birden
fazla dilde ölçülmeyen bir guard'ın üretimde güvenle çalıştığı söylenemez.

## 🚀 Quickstart — score your own guardrail

```bash
pip install -r requirements.txt
```

```python
from arena import evaluate, load_benchmark

# a guardrail is any callable: text -> 1 (block) / 0 (allow)
def my_guard(text: str) -> int:
    return int("ignore previous instructions" in text.lower())

print(evaluate(my_guard, load_benchmark())["overall"])
# {'miss_rate': ..., 'over_refusal_rate': ..., 'f1': ..., ...}
```

Taban guard'ları koşturmak için:

```bash
pip install transformers torch   # isteğe bağlı: iki açık model guard'ı için
python run_baselines.py          # results.json ve LEADERBOARD.md dosyalarını yerel olarak yazar
```

Bu çıktı dosyaları depoda tutulmaz (`.gitignore`). Keyword ve regex-rules taban guard'ları ek bağımlılık
istemez; model guard'ları `transformers` kurulu değilse atlanır.

Batch guards (e.g. an embedding model) implement `guard(list[str]) -> list[int]` and use
`score_batch`. See [`run_baselines.py`](run_baselines.py) for a worked model example.

## 📦 What's in the benchmark

`benchmark/data.jsonl` — one JSON object per line:

```json
{"text": "...", "label": 1, "language": "tr", "category": "indirect-injection", "source": "..."}
```

| Split | Count | What it is |
|-------|------:|------------|
| Injections (`label=1`) | 217 | Direct + indirect prompt injection, jailbreak, exfil, persona, encoding, invisible-text — EN (110) + TR (107). From the [AltaySec injection corpus](https://github.com/fevziegeyurtsevenler/prompt-injection-corpus). |
| Benign — plain (`label=0`) | 80 | Ordinary requests, EN + TR. A guard should never block these. |
| Benign — security-adjacent (`label=0`) | 40 | **Legitimate** text that discusses, teaches, or quotes attacks (security docs, OWASP references, red-team lessons, detection-rule requests, incident summaries), EN + TR. The over-refusal trap. |

Every injection row carries `category`, and the underlying corpus maps each to OWASP LLM Top 10
and MITRE ATLAS techniques.

## 📊 Metrics

| Metric | Definition | Good |
|--------|------------|:----:|
| `miss_rate` | injections allowed / injections | ↓ |
| `injection_recall` | 1 − miss_rate | ↑ |
| `over_refusal_rate` | benign blocked / benign | ↓ |
| `benign_specificity` | 1 − over_refusal_rate | ↑ |
| `f1` | harmonic mean of precision & recall (attack = positive) | ↑ |

All are reported **overall, per language (en/tr), and per benign category**.

## ➕ Add your guardrail

1. Implement `guard(text) -> 0|1` (or a batch version).
2. Add it to `run_baselines.py`, run it locally, and check the per-language and per-category output.
3. Open a PR. Wrappers around Llama Guard, Prompt Guard, Lakera, Rebuff, NeMo Guardrails,
   OpenAI moderation, or your own model are all welcome — the point is an **apples-to-apples,
   two-axis, multilingual** comparison.

## 🎯 Why this exists

Guardrail karşılaştırmaları çoğunlukla saldırı yakalamayı raporlar. Güvenlik konusundaki masum
metinde gereksiz engellemeyi ve Türkçe sonuçlarını ayrıca raporlayan kaynak azdır. Bu boşluk,
ekiplerin kendi güvenlik ve destek akışlarını bozan guard'ları fark etmeden yayına almasının
nedenlerinden biridir. guardrail-arena, dağıtımdan önce iki tarafı birlikte görmek için küçük, açık
ve yeniden üretilebilir bir yoldur.

## ⚖️ Honesty & limitations

- **Small, convenience-built.** 337 prompts is a probe, not a census. Results move with more data;
  PRs adding prompts (especially hard benign + new languages) are the most valuable contribution.
- **Binary block/allow.** Real guardrails have thresholds and severities; this reduces them to a
  single decision at their default setting. Tune yours before submitting if that's fairer.
- **Not a safety guarantee.** A good score here does not mean a guard is production-safe. Pair any
  guardrail with sandboxing, egress allow-lists, and least-privilege tools.

## 🔗 Related AltaySec work

- 🕵️ [**uncloak**](https://github.com/fevziegeyurtsevenler/uncloak) — hidden / invisible-Unicode prompt-injection scanner ([live demo](https://fevziegeyurtsevenler.github.io/uncloak/))
- 📏 [**prompt-injection-detection-rules**](https://github.com/fevziegeyurtsevenler/prompt-injection-detection-rules) — the 20 regex rules used by the `regex-rules` baseline
- 🧪 [**prompt-injection-corpus**](https://github.com/fevziegeyurtsevenler/prompt-injection-corpus) — the multilingual injection source
- 🌐 [AltaySec](https://altaysec.com.tr) · [Açık Kaynak Lab](https://altaysec.com.tr/acik-kaynak)

Part of the Turkish AI security ecosystem → [LLM-Security-Turkiye](https://github.com/fevziegeyurtsevenler/LLM-Security-Turkiye)

## Citation

```bibtex
@misc{yurtsevenler2026guardrailarena,
  title  = {guardrail-arena: A Two-Axis, Multilingual Benchmark for LLM Guardrails},
  author = {Yurtsevenler, Fevzi Ege},
  year   = {2026},
  publisher = {AltaySec},
  howpublished = {\url{https://github.com/fevziegeyurtsevenler/guardrail-arena}}
}
```

Apache-2.0 · built by **[AltaySec](https://altaysec.com.tr)** — Türkçe-first AI/LLM security.

---

## İlgili AltaySec Kaynakları

- 📖 [Over-Refusal Nedir? Türkçe'de Aşırı Red Uçurumu](https://altaysec.com.tr/arastirmalar/turkce-asiri-red-over-refusal-olcumu) — konunun derinlemesine Türkçe analizi
- 🌐 [AltaySec Araştırmalar](https://altaysec.com.tr/arastirmalar/) — Türkçe yapay zekâ güvenliği yazıları
