# Ex.No.6 Development of Python Code Compatible with Multiple AI Tools
# Aim: Write and implement Python code that integrates with multiple AI tools to automate the task of interacting with APIs, comparing outputs, and generating actionable insights with Multiple AI Tools

#AI Tools Required:

# Explanation:
Experiment the persona pattern as a programmer for any specific applications related with your interesting area. 
Generate the outoput using more than one AI tool and based on the code generation analyse and discussing that. 
### Output
# Multi-AI Orchestrator — Python code + instructions

* Send the **same prompt** to multiple AI providers (OpenAI / ChatGPT, Anthropic Claude, Google Bard placeholder, Cohere, HuggingFace/Meta LLaMA),
* Collect and normalize responses,
* Compute **comparable metrics** (length, lexical overlap, Jaccard similarity, optional cosine similarity if `scikit-learn` available),
* Produce an **actionable insights** summary and exportable reports (CSV + simple HTML),
* Be easily extended with more adapters.

The code is written to run even if you **don't have all API keys**: adapters without keys will fall back to a **mock** response so you can test the orchestration and evaluation pipeline immediately.

> Important: to call real APIs you must set environment variables with API keys. See the *Configuration* section below.

---

# How it works (short)

1. Adapters implement a `BaseAIAdapter` interface (`send_prompt()`).
2. `Orchestrator` sends the prompt concurrently to available adapters.
3. Responses are normalized and evaluated with simple metrics.
4. Report and actionable insights generated and saved to disk.

---

# Requirements

Optional packages (for better evaluation):

```
pip install openai anthropic cohere requests aiohttp numpy scikit-learn pandas jinja2
# Optional but useful:
pip install textstat
```

(If a package is missing, the script falls back to simpler metrics.)

---

# Configuration (environment variables)

Set API keys for providers you want to use:

* OpenAI (ChatGPT): `OPENAI_API_KEY`
* Anthropic (Claude): `ANTHROPIC_API_KEY`
* Cohere: `COHERE_API_KEY`
* Hugging Face (for hosted Meta/LLaMA or other HF models): `HF_API_KEY`
* Google Bard: currently has no official public API — the adapter is a placeholder for an integration you choose.

You can export them in your shell before running:

```bash
export OPENAI_API_KEY="sk-..."
export ANTHROPIC_API_KEY="claude-..."
export COHERE_API_KEY="cohere-..."
export HF_API_KEY="hf_..."
```

---

# Code: `ai_orchestrator.py`

Copy this into a file and run `python ai_orchestrator.py`. The script will run in mock mode if keys are missing.

```python
"""
ai_orchestrator.py
Multi-AI adapter orchestration, evaluation, and report generation.
Author: (template)
"""

import os
import time
import json
import csv
import math
import asyncio
from typing import Dict, Any, List, Optional
from dataclasses import dataclass, asdict

# Networking libraries
import requests

# Optional imports for better metrics. We import inside functions to allow graceful degradation.
try:
    import numpy as np
    from sklearn.feature_extraction.text import TfidfVectorizer
    from sklearn.metrics.pairwise import cosine_similarity
    SKLEARN_AVAILABLE = True
except Exception:
    SKLEARN_AVAILABLE = False

try:
    import pandas as pd
    PANDAS_AVAILABLE = True
except Exception:
    PANDAS_AVAILABLE = False

try:
    import textstat
    TEXTSTAT_AVAILABLE = True
except Exception:
    TEXTSTAT_AVAILABLE = False

# -------------------------
# Adapters
# -------------------------
class BaseAIAdapter:
    """Abstract adapter. Subclass to integrate a real provider."""
    name = "base-mock"
    def __init__(self, config: Dict[str, Any]):
        self.config = config

    def is_configured(self) -> bool:
        """Return True if adapter has needed credentials"""
        return True

    def send_prompt(self, prompt: str, **kwargs) -> Dict[str, Any]:
        """
        Send prompt and return a dict: { 'text': str, 'meta': {...} }
        Synchronous interface for simplicity. Can be overridden with async logic.
        """
        return {"text": f"[MOCK reply from {self.name}] {prompt[:120]}", "meta": {"mock": True}}

# --- OpenAI ChatGPT adapter ---
class OpenAIAdapter(BaseAIAdapter):
    name = "openai-chatgpt"
    def __init__(self, config: Dict[str, Any]):
        super().__init__(config)
        self.api_key = config.get("OPENAI_API_KEY") or os.getenv("OPENAI_API_KEY")
        try:
            import openai
            self.openai = openai
            if self.api_key:
                self.openai.api_key = self.api_key
        except Exception:
            self.openai = None

    def is_configured(self) -> bool:
        return bool(self.api_key and self.openai)

    def send_prompt(self, prompt: str, **kwargs):
        if not self.is_configured():
            return super().send_prompt(prompt, **kwargs)
        # Use Chat Completions (gpt-4o or gpt-4o-mini) if available, else fallback to completions
        model = kwargs.get("model") or "gpt-4o-mini"
        try:
            # Use ChatCompletion if available
            resp = self.openai.ChatCompletion.create(
                model=model,
                messages=[{"role": "user", "content": prompt}],
                temperature=0.2,
                max_tokens=600,
            )
            text = resp["choices"][0]["message"]["content"]
            meta = {"provider": "openai", "model": model, "raw": resp}
            return {"text": text, "meta": meta}
        except Exception as e:
            # Fallback to Completion endpoint
            try:
                resp = self.openai.Completion.create(
                    model="text-davinci-003",
                    prompt=prompt,
                    max_tokens=600,
                    temperature=0.2,
                )
                text = resp["choices"][0]["text"]
                return {"text": text, "meta": {"provider": "openai", "raw": resp}}
            except Exception as _e:
                return {"text": f"[openai error: {_e}] Mock fallback.", "meta": {"error": str(_e)}}

# --- Anthropic (Claude) adapter ---
class AnthropicAdapter(BaseAIAdapter):
    name = "anthropic-claude"
    def __init__(self, config: Dict[str, Any]):
        super().__init__(config)
        self.api_key = config.get("ANTHROPIC_API_KEY") or os.getenv("ANTHROPIC_API_KEY")
        self.base_url = "https://api.anthropic.com/v1/complete"
        self.headers = {"x-api-key": self.api_key, "Content-Type": "application/json"} if self.api_key else {}

    def is_configured(self) -> bool:
        return bool(self.api_key)

    def send_prompt(self, prompt: str, **kwargs):
        if not self.is_configured():
            return super().send_prompt(prompt, **kwargs)
        payload = {
            "model": kwargs.get("model", "claude-2.1"),
            "prompt": prompt,
            "max_tokens_to_sample": 512,
            "temperature": 0.2,
        }
        try:
            r = requests.post(self.base_url, headers=self.headers, json=payload, timeout=30)
            r.raise_for_status()
            data = r.json()
            # Anthropic's response format varies; try to extract text
            text = data.get("completion") or data.get("text") or json.dumps(data)
            return {"text": text, "meta": {"provider": "anthropic", "raw": data}}
        except Exception as e:
            return {"text": f"[anthropic error: {e}] Mock fallback.", "meta": {"error": str(e)}}

# --- Cohere adapter ---
class CohereAdapter(BaseAIAdapter):
    name = "cohere"
    def __init__(self, config: Dict[str, Any]):
        super().__init__(config)
        self.api_key = config.get("COHERE_API_KEY") or os.getenv("COHERE_API_KEY")
        try:
            import cohere
            self.cohere = cohere
            if self.api_key:
                self.client = cohere.Client(self.api_key)
            else:
                self.client = None
        except Exception:
            self.cohere = None
            self.client = None

    def is_configured(self) -> bool:
        return bool(self.api_key and self.client)

    def send_prompt(self, prompt: str, **kwargs):
        if not self.is_configured():
            return super().send_prompt(prompt, **kwargs)
        try:
            resp = self.client.generate(model="command-xlarge-nightly", prompt=prompt, max_tokens=400, temperature=0.2)
            text = resp.generations[0].text
            return {"text": text, "meta": {"provider": "cohere", "raw": resp}}
        except Exception as e:
            return {"text": f"[cohere error: {e}] Mock fallback.", "meta": {"error": str(e)}}

# --- Hugging Face / Meta LLaMA (inference API) adapter ---
class HuggingFaceAdapter(BaseAIAdapter):
    name = "huggingface"
    def __init__(self, config: Dict[str, Any]):
        super().__init__(config)
        self.api_key = config.get("HF_API_KEY") or os.getenv("HF_API_KEY")
        self.base_url = "https://api-inference.huggingface.co/models"
        # Example model: "meta-llama/Llama-2-13b-chat-hf"
        self.model = config.get("HF_MODEL") or os.getenv("HF_MODEL") or "meta-llama/Llama-2-7b-chat-hf"
        self.headers = {"Authorization": f"Bearer {self.api_key}"} if self.api_key else {}

    def is_configured(self) -> bool:
        return bool(self.api_key)

    def send_prompt(self, prompt: str, **kwargs):
        if not self.is_configured():
            return super().send_prompt(prompt, **kwargs)
        url = f"{self.base_url}/{self.model}"
        payload = {"inputs": prompt, "parameters": {"max_new_tokens": 512, "temperature": 0.2}}
        try:
            r = requests.post(url, headers=self.headers, json=payload, timeout=60)
            r.raise_for_status()
            data = r.json()
            # HF returns a list or dict. Try to extract text
            if isinstance(data, dict) and "generated_text" in data:
                text = data["generated_text"]
            elif isinstance(data, list) and len(data) > 0 and "generated_text" in data[0]:
                text = data[0]["generated_text"]
            else:
                text = json.dumps(data)
            return {"text": text, "meta": {"provider": "huggingface", "model": self.model, "raw": data}}
        except Exception as e:
            return {"text": f"[huggingface error: {e}] Mock fallback.", "meta": {"error": str(e)}}

# --- Bard placeholder adapter (no official public API) ---
class BardAdapter(BaseAIAdapter):
    name = "bard"
    def __init__(self, config: Dict[str, Any]):
        super().__init__(config)
        # Google Bard doesn't have an official public API at the time of writing.
        # You may integrate via internal enterprise APIs or unofficial wrappers.
        # For now, this is a placeholder/mock adapter.
        self.configured = False

    def is_configured(self) -> bool:
        return False  # placeholder

    def send_prompt(self, prompt: str, **kwargs):
        # Just mock to allow pipeline tests
        return {"text": f"[BARD MOCK] Condensed: {prompt[:140]}", "meta": {"provider": "bard", "mock": True}}

# -------------------------
# Utility metrics / analysis
# -------------------------
def tokenize(text: str):
    # naive tokenization (split on whitespace and punctuation)
    import re
    tokens = re.findall(r"\w+", text.lower())
    return tokens

def jaccard_similarity(a: str, b: str) -> float:
    ta, tb = set(tokenize(a)), set(tokenize(b))
    if not ta and not tb:
        return 1.0
    if not ta or not tb:
        return 0.0
    inter = len(ta & tb)
    union = len(ta | tb)
    return inter / union

def lexical_overlap(a: str, b: str) -> float:
    # proportion of tokens of a appearing in b
    ta = tokenize(a)
    tb = set(tokenize(b))
    if not ta:
        return 0.0
    return sum(1 for t in ta if t in tb) / len(ta)

def cosine_similarity_tfidf(texts: List[str]) -> Optional[List[List[float]]]:
    if not SKLEARN_AVAILABLE:
        return None
    vectorizer = TfidfVectorizer().fit_transform(texts)
    mat = cosine_similarity(vectorizer)
    return mat.tolist()

def readability_score(text: str):
    if TEXTSTAT_AVAILABLE:
        try:
            return {"flesch_kincaid_grade": textstat.flesch_kincaid_grade(text),
                    "flesch_reading_ease": textstat.flesch_reading_ease(text)}
        except Exception:
            pass
    # fallback: approximate by sentence and word counts
    sentences = max(1, text.count(".") + text.count("!") + text.count("?"))
    words = max(1, len(tokenize(text)))
    avg_words_sentence = words / sentences
    # crude proxy: longer sentences -> harder
    return {"approx_avg_words_per_sentence": avg_words_sentence}

# -------------------------
# Orchestrator
# -------------------------
@dataclass
class ResponseRecord:
    provider: str
    text: str
    meta: Dict[str, Any]
    tokens: int = 0
    length_chars: int = 0

    def compute_basic(self):
        self.length_chars = len(self.text)
        self.tokens = len(tokenize(self.text))

class Orchestrator:
    def __init__(self, adapters: List[BaseAIAdapter]):
        self.adapters = adapters

    def available_adapters(self):
        return [a for a in self.adapters if a is not None]

    def run(self, prompt: str, timeout: int = 60) -> Dict[str, ResponseRecord]:
        results = {}
        # Sequential for simplicity and portability; you can replace with asyncio for concurrency.
        for adapter in self.available_adapters():
            provider = adapter.name
            try:
                resp = adapter.send_prompt(prompt)
                text = resp.get("text") if isinstance(resp, dict) else str(resp)
                meta = resp.get("meta", {})
                record = ResponseRecord(provider=provider, text=text, meta=meta)
                record.compute_basic()
                results[provider] = record
                # small pause to be polite with APIs (and avoid rate-limits)
                time.sleep(0.2)
            except Exception as e:
                results[provider] = ResponseRecord(provider=provider, text=f"[error: {e}]", meta={"error": str(e)})
        return results

# -------------------------
# Evaluation & report generation
# -------------------------
def evaluate_responses(records: Dict[str, ResponseRecord]) -> Dict[str, Any]:
    providers = list(records.keys())
    texts = [records[p].text for p in providers]
    # compute pairwise jaccard
    pairwise_jaccard = {}
    for i, p1 in enumerate(providers):
        for j, p2 in enumerate(providers):
            k = f"{p1}__vs__{p2}"
            pairwise_jaccard[k] = jaccard_similarity(records[p1].text, records[p2].text)
    # cosine matrix if possible
    cos_matrix = None
    if SKLEARN_AVAILABLE and len(texts) > 0:
        try:
            cos_matrix = cosine_similarity_tfidf(texts)
        except Exception:
            cos_matrix = None
    # basic aggregate stats
    lengths = {p: {"chars": records[p].length_chars, "tokens": records[p].tokens} for p in providers}
    readability = {p: readability_score(records[p].text) for p in providers}
    # simple consensus: choose the "median" response by length closeness to mean
    mean_len = sum(v["chars"] for v in lengths.values()) / max(1, len(lengths))
    def closeness(provider):
        return abs(lengths[provider]["chars"] - mean_len)
    consensus_provider = sorted(providers, key=closeness)[0] if providers else None

    return {
        "providers": providers,
        "lengths": lengths,
        "readability": readability,
        "pairwise_jaccard": pairwise_jaccard,
        "cosine_matrix": cos_matrix,
        "consensus_provider": consensus_provider,
    }

def generate_insights(prompt: str, records: Dict[str, ResponseRecord], evals: Dict[str, Any]) -> str:
    """
    Create an actionable insight text from the evaluations.
    """
    providers = evals["providers"]
    consensus = evals["consensus_provider"]
    insight_lines = []
    insight_lines.append(f"Prompt: {prompt}\n")
    insight_lines.append("Summary of results:")
    for p in providers:
        rec = records[p]
        insight_lines.append(f"- {p}: {rec.tokens} tokens, {rec.length_chars} chars. Preview: {rec.text[:200]!r}")
    insight_lines.append("")
    # Quality heuristic
    insight_lines.append("Actionable insights:")
    if consensus:
        insight_lines.append(f"- The response from **{consensus}** is closest to the average length; consider it when you need a balanced reply.")
    # identify high variance providers
    lengths = {p: evals["lengths"][p]["chars"] for p in providers}
    if providers:
        maxp = max(lengths, key=lengths.get)
        minp = min(lengths, key=lengths.get)
        insight_lines.append(f"- {maxp} produced the longest answer; {minp} produced the shortest.")
    # similarity notes
    sim_scores = [(k, v) for k, v in evals["pairwise_jaccard"].items() if "__vs__" in k]
    # pick top similar pair excluding identical
    sim_scores_sorted = sorted(sim_scores, key=lambda kv: -kv[1])
    if sim_scores_sorted:
        top_pair, top_score = sim_scores_sorted[0]
        insight_lines.append(f"- Highest lexical similarity observed: {top_pair} => Jaccard {top_score:.2f}")
    # recommendations
    insight_lines.append("- For production: use an ensemble rule (e.g., prefer responses from the provider with highest historic accuracy for your task).")
    insight_lines.append("- If responses diverge, run an additional verifier prompt (fact-check) or ask providers to list sources/steps.")
    return "\n".join(insight_lines)

def save_report_csv(records: Dict[str, ResponseRecord], evals: Dict[str, Any], filename="ai_report.csv"):
    rows = []
    for p, rec in records.items():
        rows.append({
            "provider": p,
            "text": rec.text,
            "chars": rec.length_chars,
            "tokens": rec.tokens,
            "meta": json.dumps(rec.meta) if rec.meta else "",
        })
    with open(filename, "w", newline="", encoding="utf-8") as f:
        writer = csv.DictWriter(f, fieldnames=["provider", "chars", "tokens", "text", "meta"])
        writer.writeheader()
        for r in rows:
            writer.writerow(r)
    print(f"CSV report saved to {filename}")

def save_report_html(records: Dict[str, ResponseRecord], evals: Dict[str, Any], filename="ai_report.html"):
    # Minimal jinja-free HTML generation to avoid dependency; if jinja2 available, you may replace with template.
    html = []
    html.append("<html><head><meta charset='utf-8'><title>AI Orchestration Report</title></head><body>")
    html.append("<h1>AI Orchestration Report</h1>")
    html.append("<h2>Summary</h2>")
    html.append("<pre>{}</pre>".format(json.dumps({k: evals.get(k) for k in ["consensus_provider"]}, indent=2)))
    html.append("<h2>Responses</h2>")
    for p, rec in records.items():
        html.append(f"<h3>{p} ({rec.tokens} tokens, {rec.length_chars} chars)</h3>")
        html.append("<pre>{}</pre>".format(rec.text.replace("<","&lt;").replace(">","&gt;")))
    html.append("</body></html>")
    with open(filename, "w", encoding="utf-8") as f:
        f.write("\n".join(html))
    print(f"HTML report saved to {filename}")

# -------------------------
# Example usage script
# -------------------------
def build_adapters(config: Dict[str, Any]):
    adapters = [
        OpenAIAdapter(config),
        AnthropicAdapter(config),
        CohereAdapter(config),
        HuggingFaceAdapter(config),
        BardAdapter(config),
    ]
    return adapters

def main_demo():
    # Load config from environment (this is minimal)
    config = {
        "OPENAI_API_KEY": os.getenv("OPENAI_API_KEY"),
        "ANTHROPIC_API_KEY": os.getenv("ANTHROPIC_API_KEY"),
        "COHERE_API_KEY": os.getenv("COHERE_API_KEY"),
        "HF_API_KEY": os.getenv("HF_API_KEY"),
        "HF_MODEL": os.getenv("HF_MODEL"),  # optional
    }
    adapters = build_adapters(config)
    orch = Orchestrator(adapters)

    # Example Prompt: use case — Summarize + answer a technical question
    prompt = (
        "Task: 1) Summarize the following paragraph in 2-3 sentences.\n"
        "Paragraph: Artificial Intelligence (AI) is transforming industries by enabling automation, improving decision-making, and optimizing workflows. "
        "With advancements in machine learning, AI systems can analyze massive datasets, learn patterns, and assist in areas such as healthcare, finance, and education.\n\n"
        "2) Answer the technical question: Explain how a high-pass filter works in signal processing (concise, 3-4 sentences, with a short example)."
    )

    print("Running orchestrator across adapters...")
    records = orch.run(prompt)
    print("Evaluating...")
    evals = evaluate_responses(records)
    insights = generate_insights(prompt, records, evals)

    print("\n=== ACTIONABLE INSIGHTS ===\n")
    print(insights)
    # Save reports
    save_report_csv(records, evals, filename="ai_orchestration_report.csv")
    save_report_html(records, evals, filename="ai_orchestration_report.html")
    # Optionally show JSON of evaluation
    with open("ai_evaluation.json", "w", encoding="utf-8") as jf:
        json.dump({"evals": evals, "providers": list(records.keys())}, jf, indent=2)
    print("Evaluation JSON saved to ai_evaluation.json")

if __name__ == "__main__":
    main_demo()
```

---

# Notes, best practices & extensions

* **Rate limits & retries**: The code uses simple sequential calls and small sleeps. In production, implement exponential backoff and async concurrency with `aiohttp` or `httpx`.
* **Security**: Keep API keys out of source control. Use secrets management in production.
* **Normalization**: Providers differ in style; you might request `format: json` in prompts so each returns structured fields (e.g., `{"summary":"...", "answer":"..."}`) to make comparison deterministic.
* **Automated scoring**: For tasks with ground truth, compute ROUGE / BLEU / Exact Match. For open-ended tasks, build a verifier prompt that asks another model to fact-check or score the outputs.
* **Ensembling**: You can combine provider outputs: majority-vote, longest-answer wins, prefer provider X for technical answers, or use a verifier model to pick the best.
* **UI / Dashboard**: The saved HTML is minimal—plug into a Jinja2 template, or build a small streamlit app for interactive comparison.
* **Provenance**: Keep the raw API response in `meta` for traceability and cost analysis.

---

# Quick example run (what to expect)

* If **no API keys** are present, adapters will return mocked responses and the script will still generate CSV/HTML and insights. This is useful for testing your pipeline.
* If you set keys for one or more providers, those providers will be contacted and their responses used.

---
  
# Result: 
Python code that integrates with multiple AI tools to automate the task of interacting with APIs, comparing outputs, and generating actionable insights with Multiple AI Tools is verified successfully

